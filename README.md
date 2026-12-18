# Smootter

Real-time frame interpolation for **PotPlayer, MPC-HC and VLC** on Windows. Smootter can turn 23.976 fps video into 59.94 fps playback while keeping the original speed and audio timing. It works with your existing player without SVP.

**[Download Smootter for Windows x64](https://getsmootter.com/)** · 1.0.0 Beta 5 · 7-day full trial

![Beta 5 dashboard showing PotPlayer playing a 23.976 fps video at 59.94 fps with RIFE 4.25 Standard](screenshots/beta5-dashboard.png)

*Captured in Smootter 1.0.0 Beta 5 with simulated playback, event history and hardware readings.*

## Play your first video

1. Install Smootter and start the trial or activate your license.
2. Open **Playback**, choose your player and turn on **Enable Smootter**. For PotPlayer and MPC-HC, also turn on **Manage media-player bridge**.
3. Open **Interpolation**. Start with **Auto** and **Balanced**, set **Target FPS** to 60 in the header and click **Apply**.
4. Follow the steps for your player below. Check **Dashboard** for **Source FPS**, **Output FPS** and **Active mode**. For dropped frames, check the statistics in your player or renderer.

| Player | How to start playback |
| --- | --- |
| PotPlayer | Close any running instance, click **Launch PotPlayer with bridge** and open your video. |
| MPC-HC (preview) | Close the player, click **Launch MPC-HC with bridge** and open your video. Both MPC-HC and PotPlayer use the x64 VapourSynth Filter. |
| VLC | Click **Launch VLC with bridge** and open or drop a local SDR video into VLC. Smootter downloads and verifies the FFMS2 decoder on first use. |

To open files directly from Windows in VLC, enable **Manage VLC automatically**, click **Apply** and restart VLC. Keep Smootter running with VLC selected. If you launched VLC with the bridge button, reapply your changes and relaunch the bridge after changing profiles.

## Choose an interpolation method

**RIFE / TensorRT** and **NVIDIA Optical Flow** require a compatible NVIDIA GPU. **Blend** mixes adjacent frames and **Frame repeat** uses the nearest source frame. Both work without the AI backend.

The quality presets behave differently in **Auto** and **RIFE / TensorRT**.

| Preset | Auto | RIFE / TensorRT |
| --- | --- | --- |
| Performance | Blend | RIFE 4.25 Lite |
| Balanced | RIFE Lite | RIFE 4.25 Standard |
| Quality | RIFE Standard | RIFE 4.25 Heavy |

Auto uses RIFE for compatible 8-bit video up to 1080p with a target of up to 60 fps when the NVIDIA runtime is available. Otherwise it falls back to Blend. Check **Active mode** to see which method is running.

- **RIFE models** include Lite, Standard and Heavy. Download RIFE 4.22 Lite or 4.26 from the model menu for a custom profile. TensorRT may take time to build an engine the first time you use a model and resolution.
- **Experimental Hybrid 4K** keeps original frames at source resolution and upscales the extra frames generated at up to 1080p. For sources above 1080p, the VapourSynth bridge falls back to Blend unless Hybrid 4K is enabled and the source fits within 4096 × 2160.
- **NVIDIA Optical Flow** uses NvOFFRUC hardware acceleration and restarts motion estimation after a seek.

## Explore Beta 5

<details>
<summary>Playback and interpolation</summary>

### Playback

Check the current video, playback position and active method alongside the player controls.

![Playback view with PotPlayer bridge controls](screenshots/beta5-playback.png)

### Interpolation

Choose a preset, method and model. The CPU, RAM and GPU graphs are on the right in this example.

![Balanced preset with RIFE 4.25 Standard and Hybrid 4K enabled](screenshots/beta5-interpolation.png)

</details>

<details>
<summary>Playback rules and logs</summary>

### Playback rules

**Bypass at / above FPS** skips interpolation once the source reaches your threshold. The bridge also skips video at or above the target. Auto skips sources within 5% of the target. Enable **Scene-change protection** to keep RIFE from generating frames across hard cuts.

![Playback rules with a 50 fps bypass threshold and scene-change protection](screenshots/beta5-rules.png)

### Logs

Search events, filter by type and select a row for details. Use **Copy visible** to copy the filtered list. Check for private filenames and paths before sharing it.

![Searchable event log with a selected interpolation mode change](screenshots/beta5-logs.png)

</details>

<details>
<summary>Settings and startup screen</summary>

### Settings

Choose where the graphs appear, change the theme and logo colour, start Smootter with Windows or check for updates.

![Beta 5 settings showing startup, metrics placement, appearance and update controls](screenshots/beta5-settings.png)

### Startup screen

![Smootter Beta 5 loading the local playback profile](screenshots/beta5-splash.png)

</details>

## Playback demos

- [Hybrid 4K in PotPlayer](https://youtu.be/0e1i7WS_UcA) — Watch RIFE 4.25 Standard take a 4K wildlife clip from 29.97 to 59.94 fps.
- [Original Optical Flow demo](https://youtu.be/M_E1vqg1HIw) — See a 23.976 fps clip play at 59.94 fps and interpolation switch off during playback.

## Feedback and support

Open **Help** in Smootter for setup instructions and **Contact support** for a private message. For playback issues, include your Smootter version, GPU and driver, player version, source resolution and frame rate, target FPS, and active interpolation method. Describe what happened and how to reproduce it. For motion artefacts, a timestamp and a short description of the scene help.

## Licensing

After the seven-day trial, choose a one-time non-commercial or commercial license. Both include the same features and cover two devices. Activation and periodic license verification require internet access.

See [getsmootter.com](https://getsmootter.com/) for current licensing details. This repository provides project information and grants no open-source license to Smootter or its dependencies.
