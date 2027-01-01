<div align="center">

<img src="images/icon.png" width="88" alt="XMR Radio Broadcaster icon">

# XMR Radio Broadcaster

**A standalone Windows radio studio for the GTA World community.**

[![Windows download](https://img.shields.io/badge/Windows-v0.2.0-2c8c67)](https://github.com/xenacy/XMR-Radio-Downloads/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-XMR%20Radio-5865F2?logo=discord&logoColor=white)](https://discord.gg/DNGESxPJS)
[![Icecast](https://img.shields.io/badge/Icecast-TLS-2c8c67)](#first-time-setup)

[**Download the verified EXE**](https://github.com/xenacy/XMR-Radio-Downloads/releases/latest) · [Join the Discord community](https://discord.gg/DNGESxPJS)

No separate FFmpeg, Cloudflared, VB-Cable or BUTT installation required.

<img src="images/on-air.png" width="350" alt="XMR broadcast studio with demonstration Icecast settings"> <img src="images/finder.png" width="350" alt="XMR station finder with fictional example entries">

*Actual app interface with demonstration settings and fictional station entries.*

</div>

## Latest version: v0.2.0

- Broadcast the audio source you select to your own Icecast radio station over TLS.
- Minimise to the Windows system tray while broadcasting.
- Find GTA World stations, check approval, view connection status and copy privacy-conscious diagnostic logs.
- Receive a warning when a connected broadcast has no detectable audio for 10 seconds.
- Choose 96 or 128 kbps broadcast quality, with per-app audio and optional local monitor volume.
- Receive automatic update notifications and see a readable manual update-check result.

<details>
<summary>Monitor volume</summary>

<img src="images/monitor-volume.png" width="680" alt="Optional local monitor volume slider">

</details>

**Live broadcast and in-game GTA World radio playback tested successfully by the developer.**

## Download and update

1. Download **XMR-Radio-Broadcaster-v0.2.0.exe** from the [latest release](https://github.com/xenacy/XMR-Radio-Downloads/releases/latest) or the official XMR community Discord's #downloads channel.
2. If updating, fully exit the app (including the system tray), then delete the old EXE from your Downloads folder and run the new one. Your saved settings stay available.
3. No installer or administrator rights are required.

## First-time setup

1. Create a radio station with an Icecast host such as [Stream Repeater](https://streamrepeater.com/features/radio-hosting).
2. Enable external broadcasting with the provider's Secure (TLS) connection details, and copy those into XMR. Keep your source password private.
3. Copy the direct HTTPS listening URL from the station playlist. Enter it as the app's Public HTTPS URL.
4. Choose the audio source you intend to broadcast, play audio you have permission to share, and check the level bars.
5. Press **Start Broadcasting** and wait for **Connected**. Test the link and listen to confirm audio.

To register a new GTA World station, check the current [XM Radio UCP requirements](https://ucp.gta.world/en/xmr), including eligible Gold or Platinum Donator status. The [GTA World donation page](https://ucp.gta.world/en/funds/redeem) provides information if needed. Submit your direct listening URL only once, wait for staff approval, then use your approved station ID in-game. To look up an existing station ID, use **Find station** without registering your own.

<details>
<summary>Station setup and approval preview</summary>

<img src="images/approval.png" width="350" alt="Station approval section using example settings">

</details>

## Security and verification

Microsoft Security Intelligence completed its review of this exact v0.2.0 executable on **1 January 2027**. Final determination: **Not malware**. The previous detection was removed.

The reviewed file's full **SHA-256** fingerprint is:

`20725A655A3B678299A07AA5727BC21949D8E07BEBF22FD020223F43E0F36AA1`

Use official downloads only. Check the file in PowerShell using the command below, and compare the result to the fingerprint. The app remains unsigned, so Windows may display a publisher warning. Keep antivirus protection enabled and Microsoft Defender security intelligence up to date. If a warning persists, stop and seek support rather than bypassing it. Microsoft's review applies only to the exact file above and is not a code-signing certificate or a guarantee for future builds.

    Get-FileHash "XMR-Radio-Broadcaster-v0.2.0.exe" -Algorithm SHA256

## Support

Join the [official XMR community Discord](https://discord.gg/DNGESxPJS) for the setup video, announcements, FAQ and bug reports. Never share station passwords or other credentials in support messages.

XMR Radio Broadcaster is an unofficial community-made tool, not affiliated with or endorsed by GTA World or Rockstar Games. This repository contains verified packaged downloads and setup information only.

## Copyright and usage

© 2027 xenacy. All rights reserved in the original XMR Radio Broadcaster materials, except where otherwise stated.

XMR Radio Broadcaster is free to download and use. The source code is not publicly licensed for reuse. Please do not rebrand, redistribute modified copies, or resell the application without permission, except as otherwise permitted by applicable law or third-party licences. Third-party names and marks remain the property of their respective owners.
