# Reverse Scroll

A small Windows tray daemon written in Rust. It reverses vertical and horizontal
mouse-wheel scrolling globally until paused or exited from the tray icon.

## Build and run

```powershell
cargo build --release
.\target\release\reverse-scroll.exe
```

When upgrading from an older build, exit any running `reverse-scroll` process
first. If its tray icon is unresponsive, end it from Task Manager before starting
the new executable.

The program has no console window. Look for its icon in the Windows tray:

- **On:** a green double-arrow icon; left-click to pause.
- **Paused:** an amber pause-bars icon; left-click to resume.
- **Right-click:** open the menu with the current checked state and Exit.
- **Exit:** removes the mouse hook and tray icon.

## How it works

A `WH_MOUSE_LL` low-level mouse hook intercepts `WM_MOUSEWHEEL` and
`WM_MOUSEHWHEEL`. It queues the original delta to a hidden top-level window and
suppresses the original event. The window message loop then injects the negated
signed delta with `SendInput`, keeping slow input work out of the hook callback.

Injected events carry a custom marker so the hook passes them through without
looping. Scroll acceleration and precision settings are left untouched. The
hidden top-level window is required for reliable Shell tray callbacks.

## Limitations

- Windows may block hook installation by security software or another program.
- Applications using Raw Input can observe the original wheel event independently
  of `WH_MOUSE_LL`, so this approach is not reliable for every game or specialized
  input application.
- If reversed injection fails, the daemon tries to forward the original delta so
  scrolling is not lost.
- Elevated applications may require running Reverse Scroll with the same privilege
  level.

## Releases

The `Release` GitHub Actions workflow checks formatting, Clippy, and tests, then
builds a locked x64 Windows release executable and packages it with this README.

- Push a tag such as `v0.1.0` to build and publish a GitHub Release.
- Run the workflow manually from the Actions tab to build an artifact without
  publishing a release.
