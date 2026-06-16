# Baloo: Exclude ~/Sites from Indexing

## Symptom

Fans at max RPM, CPU 65°C at idle. `baloo_file` and `baloo_file_extractor` consuming 20-60% CPU.

## Root Cause

KDE Baloo indexing `~/Sites` including `node_modules` and `vendor` (composer) directories — massive file counts cause sustained CPU load.

## Fix

Edit `~/.config/baloofilerc` and add the exclude:

```ini
[General]
dbVersion=2
exclude folders[$e]=/home/chris/Sites
```

Then restart Baloo:

```bash
balooctl6 suspend && balooctl6 resume
```

## Notes

- `balooctl6 config excludeFolder /path` command exists but did not persist to config on this system — direct file edit required.
- `[$e]` suffix is KDE config convention meaning "expand environment variables"; Baloo expects it on this field.
- `no_turbo` was already `1` (turbo disabled) — not a factor.
- Alternative considered: per-directory `.metadata_never_index` files + inotifywait service — rejected as overly complex vs. excluding the whole Sites dir.

## Verify

```bash
balooctl6 status
# should not show ~/Sites paths being indexed
sensors | grep -E "Core|Package"
# temps should drop after a few minutes
```
