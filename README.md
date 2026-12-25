# Smootter

Real-time frame interpolation for **PotPlayer, MPC-HC, Zoom Player and VLC** on Windows. Smootter can turn 23.976 fps video into 59.94 fps playback while keeping the original speed and audio timing. It works with your existing player without SVP. Try the optional [YouTube preview for Chrome](#youtube-in-chrome-preview) for videos up to 1080p.

**[Download Smootter 1.0.0 RC1 for Windows x64](https://getsmootter.com/downloads/Smootter-Setup-1.0.0-rc1-Unsigned-x64.exe)** · [Release notes](https://getsmootter.com/#changelog) · 7-day full trial

**New in Release Candidate 1** · [Smart Performance Check](#smart-performance-check) helps you choose a method and model for your PC. RC1 also adds Zoom Player support, improves [MPC-HC audio sync](https://github.com/sdotter/smootter/issues/1) after slowdowns and corrects washed-out colors on some camera streams.

<details>
<summary>Installer and SHA-256 checksum</summary>

This installer is unsigned. Windows may show an unknown publisher. The [release manifest](https://getsmootter.com/release.json) lists the current download and checksum.

`Smootter-Setup-1.0.0-rc1-Unsigned-x64.exe`

`91933D173D8983E39B2328D3677BF2737D52E08F2D93D48CB5ABEEB866C8DF1A`

</details>

![Smootter Beta 8 dashboard showing source and output frame rates](screenshots/beta8-dashboard.png)

*Captured in Smootter 1.0.0 Beta 8 with simulated playback, event history and hardware readings.*

## Play your first video

1. Install Smootter and start the trial or activate your license.
2. With your player closed, open **Settings → Performance** and run **Quick check**. You can skip this step and return to it later.
3. Choose your **Media player** in Smootter and turn on **Enable Smootter**. For PotPlayer, MPC-HC and Zoom Player, also turn on **Manage media-player bridge**.
4. Open **Interpolation**. Start with **Auto** and **Balanced**, set **Target FPS** to 60 and click **Apply**.
5. Launch your player as shown below. Check **Dashboard** for **Source FPS**, **Output FPS** and **Active mode**. Check your player or renderer for dropped frames and audio sync.

| Player | How to start playback |
| --- | --- |
| PotPlayer | Close any running instance, click **Launch PotPlayer with bridge** and open your video. |
| MPC-HC (preview) | Close the player, click **Launch MPC-HC with bridge** and open your video. Both MPC-HC and PotPlayer use the x64 VapourSynth Filter. |
| Zoom Player MAX 23 or later | Use ExternalEngine64 and LAV Filters x64. Close Zoom Player, click **Launch Zoom Player with bridge**, select **PC** on first use and open a local H.264 video. Smootter uses a separate Smart Play profile. |
| VLC | Click **Launch VLC with bridge** and open or drop a local SDR video into VLC. Smootter downloads and verifies the FFMS2 decoder on first use. |

To open files directly from Windows in VLC, enable **Manage VLC automatically**, click **Apply** and restart VLC. Keep Smootter running with VLC selected. If you launched VLC with the bridge button, reapply your changes and relaunch the bridge after changing profiles.

## Smart Performance Check

Close your player and open **Settings → Performance**. Tests run on your PC and reuse saved measurements. You don’t need to download any models. A new TensorRT engine can take several minutes to prepare. You can pause and resume a check.

| Choose | What it tests |
| --- | --- |
| **Quick check** | Built-in options at 1080p25 and 4K 23.976 fps. It uses your target FPS and includes your last video format when applicable. |
| **Smart check** | Each compatible installed method or model on three inputs. It tests 720p30 and 1080p25 at 60 fps, plus 4K 23.976 at 59.94 fps. With 12 compatible options, that’s 36 checks before reusing saved results. |
| **Advanced** | A specific method, model and source format at the selected target FPS. Use this to verify an estimate or a **Not tested** result. |

Hover over a method or model in **Interpolation** to see which video format the result covers. **Runs smoothly** reflects a measurement. **Likely smooth** is an estimate. A completed Quick check can still leave optional models or other formats **Not tested**.

Smootter can disable a choice when a matching measurement shows it cannot keep up. Estimates only give advice. **Advanced → Allow unsupported configurations** lets you override performance limits and turns off automatic reductions during playback. Hardware and format requirements still apply.

If playback keeps falling behind in a managed DirectShow player, **Auto** can temporarily switch to a lighter method. With a manual selection, Smootter warns you first. Your saved profile stays intact.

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

These are the starting choices for each preset. **Auto** can adjust them based on the video and measurements from your PC.

| Preset | Auto | RIFE / TensorRT |
| --- | --- | --- |
| Performance | Blend | RIFE 4.25 Lite |
| Balanced | RIFE 4.25 Lite | RIFE 4.25 Standard |
| Quality | RIFE 4.25 Standard | RIFE 4.25 Heavy |

On compatible NVIDIA hardware, Auto can use RIFE for 8-bit video up to 1080p at targets up to 60 fps. For higher resolutions, see [Hybrid 4K](#use-hybrid-4k-with-a-local-player). Check **Active mode** to see which method is running.

### Download a RIFE model

Open **Interpolation**, select **RIFE / TensorRT** and open the **AI model** menu. Click **Download** next to a model to use it in a custom profile. Smootter verifies the download and selects the installed model. TensorRT may take time to build an engine the first time you use a model and resolution.

| Availability | Models |
| --- | --- |
| Built in | RIFE 4.25 Lite, 4.25 Standard, 4.25 Heavy |
| Optional downloads | RIFE 4.9, 4.13, 4.15 Lite, 4.18, 4.22 Lite, 4.26, 4.26 Heavy |

Run **Smart check** after installing a model, or use **Advanced** to test just that model for a specific format.

![RIFE model menu with its themed scrollbar and optional downloads](screenshots/beta8-models.png)

### Use Hybrid 4K with a local player

Select **RIFE / TensorRT**, enable **Hybrid 4K** and click **Apply**. For supported sources up to 4096 × 2160, Smootter keeps original frames at full resolution and upscales the extra frames generated at up to 1080p. Those extra frames may look softer. VLC requires SDR.

With Hybrid 4K enabled, you can switch back to **Auto**. On the VapourSynth bridge, Auto can use RIFE for 4K when a matching measurement shows at least 20% headroom. Otherwise it normally uses Blend.

## Screenshots

These screenshots show Beta 8. RC1 adds **Settings → Performance** and performance indicators to the method and model menus.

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

Choose **Dashboard & startup** to start Smootter with Windows and preview **Metrics placement** before saving. Use **Appearance** to change the theme and logo colour, **YouTube in Chrome** to enable the preview, **Performance** to test your setup and **Updates** to check for a new version.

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
