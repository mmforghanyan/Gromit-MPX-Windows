# Gromit-MPX for Windows 1.9.0 — Eraser Only

Unofficial Windows-native port based on Gromit-MPX 1.9.0.

## Features

- Transparent desktop annotation overlay.
- Pen, line, rectangle, circle, smooth and orthogonal drawing tools.
- Live eraser (incremental while the pointer moves).
- Recolor, arrowheads, line-length labels, undo/redo and clear screen.
- System Tray controls and opacity presets.
- CFG-based keyboard shortcuts and mouse-button/modifier mappings.

## Install

1. Download the Windows x64 ZIP asset.
2. Extract the complete archive.
3. Run `Gromit-MPX.exe`.
4. Press `F9` to toggle drawing mode.

Keep the full extracted folder together. The self-contained package does not require a separate .NET Runtime.

## Default shortcuts

- `F9`: Toggle drawing
- `Shift+F9`: Clear screen
- `Ctrl+F9`: Show/hide overlay
- `Alt+F9`: Exit
- `F8`: Undo
- `Shift+F8`: Redo

See `windows/SHORTCUTS.md` for default mouse mappings and tray controls.

## Known limitations

No XInput2 multi-pointer, tablet pressure-sensitive input or dedicated stylus rear-eraser support. Some drawing algorithms are Windows-native compatibility implementations.

## Build status

Publish a binary only after building and testing this exact source on Windows 10/11 x64. The source archive itself does not include a prebuilt EXE.

This is an unofficial port. Preserve upstream attribution and license notices.
