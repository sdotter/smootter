# Smootter

Real-time frame interpolation for PotPlayer and MPC-HC on Windows.

Smootter adds intermediate frames during video playback for smoother motion, while keeping the original playback speed and audio timing. It's an alternative to SVP for people who want to use RIFE or NVIDIA Optical Flow with their existing player.

**[Website & download](https://getsmootter.com)**

## What it supports

- **RIFE 4.25 with TensorRT** for AI frame interpolation, with Lite, Standard and Heavy model options.
- **NVIDIA Optical Flow (NvOFFRUC)** for GPU-based interpolation.
- **Blend and nearest-frame modes** as basic compatibility options.
- **PotPlayer integration** through a VapourSynth bridge.
- **MPC-HC integration**, currently available as a preview.
- **Playback profiles and live status** to see what the player and interpolation are doing.
- **Scene-change detection** to avoid interpolating across hard cuts.
- **Seeking and resume handling** that re-primes the Optical Flow session after timeline jumps.

For example, compatible content can be interpolated from 23.976 fps to 59.94 fps without speeding up the video.

## Screenshots

### Main application

<img src="https://getsmootter.com/screenshots/smootter-dashboard.png" alt="Smootter main application window" width="800">

### Interpolation modes

<img src="https://getsmootter.com/screenshots/smootter-method-menu.png" alt="Smootter interpolation method menu" width="360">

## Requirements

- **Windows x64**.
- **PotPlayer**, or **MPC-HC** if you want to try the preview integration.
- A **compatible NVIDIA GPU** for RIFE/TensorRT and NVIDIA Optical Flow.
- An internet connection for license activation and periodic verification.

Blend and nearest-frame compatibility modes can be used without the AI backend. Performance depends on your GPU, the source resolution and frame rate, the target frame rate, and the interpolation mode.

## Getting started

1. Download the Windows installer from [getsmootter.com](https://getsmootter.com).
2. Install and open Smootter.
3. Choose PotPlayer or the MPC-HC preview.
4. Select an interpolation method and target frame rate, then apply your settings.
5. Launch your player through Smootter and open a video.

Check the live playback status to see which interpolation method is active.

The version currently listed on the website is **0.9.9 Release Candidate 3**. Check the website for the latest installer.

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

