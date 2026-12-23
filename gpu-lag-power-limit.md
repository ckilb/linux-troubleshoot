# Cursor, animations and typing lag under CPU load (Intel Lunar Lake power limit)

## Symptom

As soon as a few processes are busy (tests, builds, PHP), the mouse cursor stutters, animations drop frames and keystrokes
arrive late. It also happens when all of the load is pinned to the four efficient cores and the four fast cores are idle.

## System

- Dell 16 Plus DB16250, Intel Core Ultra 7 258V (Lunar Lake, 4 fast + 4 efficient cores, Arc 140V graphics)
- Aurora 45 (Fedora 45 Kinoite base), kernel 7.3.9, KDE Plasma on Wayland, `thermald` 2.5.13

## Root cause

**Processor and graphics share one power budget, and it is 17 W for longer loads.** Busy cores use it up, the graphics is held
at its lowest clock, and the graphics draws the cursor and every frame.

It is not the scheduler: over 12 seconds under load, KWin's main thread waited less than 1 ms in total for a core.

There are two long-term limits, and the lower one wins:

| Interface | `long_term` | `short_term` |
|---|---:|---:|
| `intel-rapl` (MSR) | 30 W | 37 W |
| `intel-rapl-mmio` | **17 W** | 37 W |

Intel's [specification](https://www.intel.com/content/www/us/en/products/sku/240957/specifications.html) says 17 W base and
37 W maximum turbo power. Who writes the 17 W here, the firmware or `thermald`, is not known.

## Diagnose

Everything here works without root. Run it while the load is on and the cursor lags:

```bash
# the limits, in watts
for d in /sys/class/powercap/intel-rapl:0 /sys/class/powercap/intel-rapl-mmio:0; do
  echo "$(basename "$d"): $(( $(cat "$d/constraint_0_power_limit_uw") / 1000000 )) W"
done

# how often the graphics says "held back by the long-term power limit", in 100 samples over 25 seconds
f=$(ls -d /sys/class/drm/card*/device/tile0/gt0/freq0 | head -1); n=0
for i in $(seq 100); do [ "$(cat "$f/throttle/reason_pl1")" = 1 ] && n=$((n+1)); sleep 0.25; done
echo "throttled in $n of 100 samples, clock now $(cat "$f/act_freq") MHz of $(cat "$f/max_freq")"
```

The `tile0/gt0/freq0` files belong to the `xe` driver. `i915` has other paths.

## Fix

Raise the lower limit to 25 W. To try it until the next reboot:

```bash
echo 25000000 | sudo tee /sys/class/powercap/intel-rapl-mmio:0/constraint_0_power_limit_uw
```

To keep it, install [`power-limit-25w.service`](power-limit-25w.service). It runs at boot and after every wake-up:

```bash
sudo install -m 644 power-limit-25w.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now power-limit-25w.service
```

## Result

Measured with the efficient cores fully busy for 45 to 60 seconds. Only the 45 % comes from 15 seconds of real work (tests and
PHP) on all four of them:

| Busy cores | Graphics throttled at 17 W | at 25 W | Package temperature at 25 W |
|---|---:|---:|---|
| 2 | 14 % of samples | **0 %** | 70 °C on average, 86 °C peak |
| 4 | 45 % of samples | **0 %** | 77 °C on average, 90 °C peak |

With two busy cores it was 70 °C on average and 84 °C at the peak before, so the change costs almost no heat there. The lag is
gone.

## Notes

- **Is it safe?** 25 W is below the 30 W of the other limit and well below the 37 W maximum turbo power. The thermal protection is in the chip and
  stays on. The price is more heat and fan noise under long load, and a shorter battery life under load.
- **Without root** it also helps to use fewer cores for background work: the same load on two efficient cores instead of four
  brought the throttling from 45 % down to 14 %. `nice` does not help, because the cores still draw the power.
- **Containers:** a CPU limit on a user session does not reach Docker containers, they run in `system.slice`. Limit them with
  `docker update --cpuset-cpus 6,7 <name>`.
- **Another laptop** has other limits. Look at both interfaces first, and stay below the processor's maximum turbo power.

## Verify

```bash
cat /sys/class/powercap/intel-rapl-mmio:0/constraint_0_power_limit_uw    # 25000000
systemctl is-enabled power-limit-25w.service                             # enabled
```

Still to check: whether the value survives a reboot and a suspend with the service installed.

## Undo

```bash
sudo systemctl disable power-limit-25w.service    # 17 W again after the next reboot
```
