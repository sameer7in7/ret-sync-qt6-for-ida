# ret-sync-qt6

[ret-sync](https://github.com/bootleg/ret-sync) IDA plugin ported from Qt5 (PyQt5) to Qt6 (PySide6).

IDA Pro 9.2+ switched from Qt5 to Qt6, breaking all PyQt5-based plugins. This is the fixed version.

## Install

Copy `SyncPlugin.py` and `retsync/` to your IDA plugins folder:

```
%APPDATA%\Hex-Rays\IDA Pro\plugins\
```

## What changed

- Qt5 (`PyQt5`) → Qt6 (`PySide6`)
- `QProcess.error` signal → `errorOccurred`
- `QProcess.start(cmdline)` → `QProcess.start(program, args)`
- Scoped enums + `isChecked()` for Qt6 compatibility
- `self.broker` initialized before signals fire

## Tested

- IDA Pro 9.3 / Python 3.12 / Windows / x64dbg v2026-05-27

## License

GPLv3 — same as [upstream](https://github.com/bootleg/ret-sync).
