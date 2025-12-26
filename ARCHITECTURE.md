# Windows Screen Recorder – Technical Architecture

## Goals and Scope
- Lightweight, stable screen recorder for Windows 10/11.
- Capture screen + microphone + system audio simultaneously.
- MP4 output with auto-save and crash/power-loss recovery; pause/resume support.
- Basic, clean UI with settings for devices, save path, and optional quality presets.

## Proposed Stack
- Runtime/UI: .NET 6/7 with WPF (native feel, low overhead).
- Video capture: Windows Graphics Capture API (WinRT, Win10+); fallback DXGI desktop duplication if needed.
- Video encode: Media Foundation H.264 (hardware accelerated when available, software fallback).
- Audio capture: WASAPI microphone + WASAPI loopback (system audio).
- Audio encode: Media Foundation AAC.
- Container: MP4 via Media Foundation sink writer.

## High-Level Architecture
- **UI Layer (WPF):** Main window, region selector (full/window/area), status indicator, control bar (Start/Pause/Resume/Stop), settings dialog, optional hotkey prompts.
- **Application Core:**
  - `SessionController`: Orchestrates lifecycle, coordinates video/audio engines, state transitions, timers, hotkeys.
  - `CaptureManager`:
    - `VideoCaptureService`: GraphicsCapture/DXGI source → MF H.264 encoder.
    - `AudioCaptureService`: Mic capture + loopback capture → mixer → MF AAC encoder.
    - `Muxer`: MP4 muxing, periodic flush; temp file handling for crash safety.
  - `SettingsService`: Load/save config (JSON in AppData), validation, defaults.
  - `HotkeyService` (optional): Registers global shortcuts with conflict detection.
  - `Health/RecoveryService`: Handles crash/system shutdown recovery and file promotion.
- **Persistence:**
  - Default save directory (user-configurable), temp working directory, final MP4 output.
  - Session manifest with start time, devices, settings, temp file paths.

## Recording Flow
- **Start:** Validate devices/paths; select source (screen/window/region). Initialize video (GraphicsCapture) and audio (WASAPI mic + loopback). Create temp MP4 via sink writer; write session manifest; start capture threads; show status.
- **Pause/Resume:** Pause capture pipelines while keeping writer open to avoid container restart.
- **Stop:** Stop capture; finalize writer; promote temp file to final MP4; delete manifest.
- **Crash/Power-loss Recovery:** Recording writes directly to temp MP4 with periodic flush and frequent keyframes; on restart, detect manifest + temp, finalize/promote, and surface recovery prompt.

## Key Models and Interfaces
- `SessionController`: `StartAsync`, `Pause`, `Resume`, `StopAsync`, `RecoverPendingSessions`.
- `CaptureProfile`: source type (screen/window/region), resolution mode, FPS target, bitrate mode (optional CBR/VBR).
- `AudioDeviceConfig`: mic device ID, system-audio enabled flag, optional levels.
- `SettingsModel`: default save path, hotkeys, quality preset, last-used source.
- `RecorderState`: Idle, Recording, Paused, Stopping, Recovering.

## Performance and Quality
- Prefer hardware H.264 (NVENC/QuickSync/AMD) via Media Foundation; auto software fallback.
- Default target: 1080p @ 30 fps; optional downscale if GPU under load.
- Backpressure handling: drop frames when encoder queue grows; surface warning.
- Audio: 48 kHz stereo AAC, 128–192 kbps.
- Use shared GPU surfaces to minimize copies; keep UI thread light.

## Reliability and Safety
- Periodic flush + keyframes ensure playable partial MP4.
- Manifest + temp file promotion for crash recovery.
- Graceful shutdown hooks (SessionEnding/Power events) to stop/persist.
- Watchdogs on capture threads; optional restart if device disappears.

## Settings and UX
- Settings dialog: mic dropdown (WASAPI devices), system-audio toggle, save path picker, quality preset (resolution/FPS/bitrate), optional hotkeys, optional launch-on-startup.
- Status: live timer, red recording indicator, audio level meters (mic/system).
- Region selection overlay for area capture.

## Security and Privacy
- Local-only storage; no data egress.
- Signed binaries; installer requests only necessary permissions.
- Clear recording indicator; no hidden capture.

## Testing Strategy
- Unit: settings serialization, device selection, manifest/recovery logic.
- Integration: start/pause/resume/stop flows, mux integrity, mixed audio sync.
- System: long-run capture, crash/power-loss simulation, device hot-plug, multi-monitor, high-DPI.
- Performance: CPU/GPU under load, thermal, disk I/O limits, low-space behavior.

## Deliverables
- Full source with build instructions (dotnet build + Windows SDK prerequisites).
- Installer script (WiX or MSIX) and optional portable build.
- User guide (PDF/README) covering usage, settings, hotkeys, recovery.
- Sample configs and logs for debugging (optional).

## Open Choices (to confirm)
- Proceed with .NET 6/7 + WPF + GraphicsCapture + Media Foundation stack?
- Allow automatic software fallback when hardware encode unavailable?
- Hotkeys and region selection: must-have for v1 or nice-to-have?
- Is 1080p30 the acceptable default, or enforce selectable presets?

