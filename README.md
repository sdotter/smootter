# Smootter

Real-time frame interpolation for PotPlayer, MPC-HC and VLC on Windows.

Smootter adds intermediate frames during video playback for smoother motion, while keeping the original playback speed and audio timing. It's an alternative to SVP for people who want to use RIFE or NVIDIA Optical Flow with their existing player.

**[Website & download](https://getsmootter.com)**

## What it supports

- **RIFE 4.25 with TensorRT** for AI frame interpolation, with Lite, Standard and Heavy models built in. RIFE 4.22 Lite and 4.26 are optional downloads.
- **Experimental Hybrid 4K** keeps original frames at their source resolution. RIFE generates intermediate frames at up to 1080p and Smootter upscales them to match the 4K source.
- **NVIDIA Optical Flow (NvOFFRUC)** for GPU-based interpolation.
- **Blend and Frame repeat modes** as basic compatibility options.
- **PotPlayer integration** through a VapourSynth bridge.
- **MPC-HC integration**, currently available as a preview.
- **VLC playback** for local video files, with optional automatic connection when you open VLC yourself.
- **Playback dashboard and event log** show source and output frame rates, the active interpolation method and recent playback events.
- **Scene-change detection** to avoid interpolating across hard cuts.
- **Seeking and resume handling** that re-primes the Optical Flow session after timeline jumps.

For example, compatible content can be interpolated from 23.976 fps to 59.94 fps without speeding up the video.

## Playback demos

- [Hybrid 4K in PotPlayer](https://youtu.be/0e1i7WS_UcA) — Watch RIFE 4.25 Standard take a 4K wildlife clip from 29.97 to 59.94 fps.
- [Original Optical Flow demo](https://youtu.be/M_E1vqg1HIw) — See a 23.976 fps clip play at 59.94 fps and interpolation switch off during playback.

## Screenshots

### Playback dashboard

<img src="screenshots/beta2-dashboard.png" alt="Smootter playback dashboard" width="900">

<details>
<summary>View interpolation settings, event history, menus and startup screen</summary>

### Interpolation settings

<img src="screenshots/beta2-interpolation.png" alt="Smootter interpolation settings" width="800">

### Playback event log

<img src="screenshots/beta2-event-log.png" alt="Smootter playback event log" width="800">

### Interpolation method menu

<img src="screenshots/beta2-methods.png" alt="Smootter interpolation method menu" width="400">

### RIFE model menu

<img src="screenshots/beta2-models.png" alt="Smootter rife model menu" width="400">

### Startup screen

<img src="screenshots/beta2-splash.png" alt="Smootter startup screen" width="480">

</details>

## Requirements

- **Windows x64**.
- **PotPlayer**, **VLC** or **MPC-HC** (preview).
- A **compatible NVIDIA GPU** for RIFE/TensorRT and NVIDIA Optical Flow.
- An internet connection for license activation and periodic verification.

Blend and nearest-frame compatibility modes can be used without the AI backend. Performance depends on your GPU, the source resolution and frame rate, the target frame rate, and the interpolation mode.

## Getting started

1. Download the Windows installer from [getsmootter.com](https://getsmootter.com).
2. Install and open Smootter.
3. Choose your media player in **Playback profile**.
4. Select an interpolation method and target frame rate, then apply your settings.
5. Launch your player through Smootter and open a video.

For VLC, click **Launch VLC with bridge** and open a local video. On first use, Smootter downloads and verifies the FFMS2 decoder. To open files directly in VLC, enable **Manage VLC automatically** and restart VLC.

During playback, check the dashboard for the source frame rate, output frame rate and active interpolation method.

The screenshots above show **1.0.0-beta2**. The [download page](https://getsmootter.com/) lists the latest Windows installer.

## Feedback

Feedback on motion artefacts, frame pacing, seeking and player compatibility is welcome, especially from people familiar with SVP, VapourSynth or RIFE.

When reporting a problem, please include:

- Smootter version.
- GPU model and driver version.
- Player and player version.
- Source resolution and frame rate.
- Target frame rate and interpolation method.
- What happened and how to reproduce it.

A short description of the scene where an artefact appears can also help.

## Licensing

Smootter is commercial software with one-time licenses for personal/non-commercial use or commercial use. Both options include the same features and support two devices.

See [getsmootter.com](https://getsmootter.com) for current licensing details. This repository provides project information; it does not grant an open-source license to the application or its dependencies.

