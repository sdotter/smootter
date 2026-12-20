# Smootter

Real-time frame interpolation for **PotPlayer, MPC-HC and VLC** on Windows. Smootter can turn 23.976 fps video into 59.94 fps playback while keeping the original speed and audio timing. It works with your existing player without SVP. Try the optional [YouTube preview for Chrome](#youtube-in-chrome-preview) for videos up to 1080p.

**[Download Smootter for Windows x64](https://getsmootter.com/)** · 1.0.0 Beta 8 · 7-day full trial

![Smootter Beta 8 dashboard showing source and output frame rates](screenshots/beta8-dashboard.png)

*Captured in Smootter 1.0.0 Beta 8 with simulated playback, event history and hardware readings.*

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

## YouTube in Chrome (preview)

Play a 24, 25 or 30 fps video in your usual Chrome window. The preview targets 60 fps, or 59.94 fps for 23.976 and 29.97 fps sources. Processing happens on your PC. YouTube keeps its own playback controls and subtitles.

The Windows x64 installer registers a local helper. The preview is off by default. To set it up in Chrome 148 or later, remove any earlier Smootter test extension first.

1. In Smootter, open **Settings → YouTube in Chrome** and select **Copy folder path**.
2. Open `chrome://extensions`, enable **Developer mode**, select **Load unpacked** and paste the copied path into the folder picker.
3. Back in Smootter, turn on **Smooth playback** and click **Save**. Leave Smootter running with its main switch on.
4. Reload YouTube and play a video at normal speed. Use **Alt + Shift + S** to compare playback with and without smoothing in the current tab.

![YouTube in Chrome settings with the preview switch and one-time setup](screenshots/beta8-youtube.png)

For 1080p interpolation, start with a 16:9 SDR video and choose **RIFE / TensorRT → RIFE 4.25 Lite** on a compatible NVIDIA GPU. Smootter buffers the video briefly and delays audio to help keep them in sync. If a RIFE frame arrives late, Blend fills the gap. Actual frame rates depend on your hardware.

<details>
<summary>Preview limits and the Chrome dashboard</summary>

The preview processes one visible YouTube watch page at a time. Supported frame rates are 15, 20, 23.976, 24, 25, 29.97 and 30 fps. It skips Shorts, ads, protected video, picture-in-picture, sources above 1080p and videos already running at 50 or 60 fps. If the video is in 4K, set YouTube quality to 1080p. Blend uses the source resolution. Optical Flow and Frame repeat process video at 576p.

![Example of Smootter reporting YouTube playback in Chrome with simulated readings](screenshots/beta8-chrome.png)

</details>

## Choose an interpolation method

**RIFE / TensorRT** and **NVIDIA Optical Flow** require a compatible NVIDIA GPU. NVIDIA Optical Flow uses NvOFFRUC hardware acceleration and restarts motion estimation after a seek. **Blend** mixes adjacent frames and **Frame repeat** uses the nearest source frame. Both work without the AI backend.

The quality presets behave differently in **Auto** and **RIFE / TensorRT**.

| Preset | Auto | RIFE / TensorRT |
| --- | --- | --- |
| Performance | Blend | RIFE 4.25 Lite |
| Balanced | RIFE 4.25 Lite | RIFE 4.25 Standard |
| Quality | RIFE 4.25 Standard | RIFE 4.25 Heavy |

For local players, Auto uses RIFE for compatible 8-bit video up to 1080p with a target of up to 60 fps when the NVIDIA runtime is available. Otherwise it falls back to Blend. Check **Active mode** to see which method is running.

### Download a RIFE model

Open **Interpolation**, select **RIFE / TensorRT** and open the **AI model** menu. Click **Download** next to a model to use it in a custom profile. Smootter verifies the download and selects the installed model. TensorRT may take time to build an engine the first time you use a model and resolution.

| Availability | Models |
| --- | --- |
| Built in | RIFE 4.25 Lite, 4.25 Standard, 4.25 Heavy |
| New downloads in Beta 7 | RIFE 4.9, 4.13, 4.15 Lite, 4.18, 4.26 Heavy |
| Other downloads | RIFE 4.22 Lite, 4.26 |

Use the short descriptions in the menu as starting points. Smootter’s 1080p tests used synthetic motion patterns. Results vary with the footage and GPU. Hover over **Download** to see the file size for the five new models.

![RIFE model menu with its themed scrollbar and optional downloads](screenshots/beta8-models.png)

### Use Hybrid 4K with a local player

For PotPlayer, MPC-HC or VLC, select **RIFE / TensorRT**, enable **Hybrid 4K** and click **Apply**. The experimental mode keeps original frames at source resolution and upscales the extra frames generated at up to 1080p. VLC requires SDR. For sources above 1080p, the VapourSynth bridge falls back to Blend unless Hybrid 4K is enabled and the source fits within 4096 × 2160. Auto uses Blend for 4K.

## Explore Beta 8

<details>
<summary>Playback and interpolation</summary>

### Playback

Check the current video, playback position and active method alongside the player controls.

![Playback view with PotPlayer bridge controls](screenshots/beta8-playback.png)

### Interpolation

Choose a preset, method and model. The YouTube preview follows your method changes while the video plays. You can move the CPU, RAM and GPU graphs in **Settings**.

![Interpolation settings and RIFE options](screenshots/beta8-interpolation.png)

![Interpolation method menu](screenshots/beta8-methods.png)

</details>

<details>
<summary>Playback rules and logs</summary>

### Playback rules

**Bypass at / above FPS** skips interpolation once the source reaches your threshold. The bridge also skips video at or above the target. Auto skips sources within 5% of the target. Enable **Scene-change protection** to keep RIFE from generating frames across hard cuts.

![Playback rules, bypass threshold and scene-change protection](screenshots/beta8-rules.png)

### Logs

Search events, filter by type and select a row for details. Use **Copy visible** to copy the filtered list. Check for private filenames and paths before sharing it.

![Searchable event log in Smootter](screenshots/beta8-logs.png)

</details>

<details>
<summary>Settings and startup screen</summary>

### Settings

Choose **Dashboard & startup** to start Smootter with Windows and preview **Metrics placement** before saving. Use **Appearance** to change the theme and logo colour, **YouTube in Chrome** to enable the preview and **Updates** to check for a new version.

![Smootter settings with the sidebar and live graph placement preview](screenshots/beta8-settings.png)

### Startup screen

![Smootter Beta 8 startup screen](screenshots/beta8-splash.png)

</details>

## Playback demos

- [Hybrid 4K in PotPlayer](https://youtu.be/0e1i7WS_UcA) — Watch RIFE 4.25 Standard take a 4K wildlife clip from 29.97 to 59.94 fps.
- [Original Optical Flow demo](https://youtu.be/M_E1vqg1HIw) — See a 23.976 fps clip play at 59.94 fps and interpolation switch off during playback.

## Feedback and support

Open **Help** in Smootter for setup instructions and **Contact support** for a private message. For playback issues, include your Smootter version, GPU and driver, player or Chrome version, source resolution and frame rate, target FPS, and active interpolation method. Describe what happened and how to reproduce it. For motion artefacts, a timestamp and a short description of the scene help.

## Licensing

Smootter includes a seven-day trial. Non-commercial and commercial licenses are one-time purchases. Both include the same features and cover two devices. Activation and periodic license verification require internet access.

See [getsmootter.com](https://getsmootter.com/) for current licensing details. This repository provides project information and grants no open-source license to Smootter or its dependencies.
