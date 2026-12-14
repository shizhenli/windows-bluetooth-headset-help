---
title: "Windows 11 Bluetooth Headphones No Sound: Check the Default Output and Format"
description: "Windows 11 shows your Bluetooth headphones connected but silent. Check the default output device and audio format to restore sound, with a rollback note."
seo_title: "Windows 11 Bluetooth Headphones No Sound: Default Output and Format Fix"
seo_description: "Windows 11 shows your Bluetooth headphones connected but silent. Check the default output device and audio format to restore sound, with a rollback note."
keywords:
  - "windows 11 bluetooth headphones no sound"
date: 2026-12-14T11:13:17+08:00
publishDate: 2026-12-14T11:13:17+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

## Troubleshooting

Your Windows 11 PC says the Bluetooth headset is connected, but the earpieces stay silent and you have not yet run a controlled diagnosis. Start by opening Settings > System > Sound. Under Output, confirm the headset is selected as the default device, not just listed. If the output meter beside it moves during playback but you hear nothing, Windows is sending audio to the wrong endpoint or an incompatible format. Click the headset entry, then check the format under Advanced. Set it to 16-bit, 44100 Hz or 48000 Hz, and apply. If the meter does not move at all, the headset is connected for calls only; open Control Panel > Devices and Printers, right-click the headset, choose Properties > Services, and tick Audio Sink, then reconnect. This is the most common cause of **windows 11 bluetooth headphones no sound** when the device appears connected. Next, run the built-in verification: play a short local audio file and watch the output meter. A moving meter with no sound means the format or endpoint is wrong; a still meter means the headset is not receiving the audio stream. If you changed the format, note the original value so you can roll back if other apps distort. If sound returns but the microphone fails, revisit Services and confirm Hands-Free Telephony is enabled. When these checks leave the output silent, [Ask for help](/#consult) with your device name and the meter result.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")
