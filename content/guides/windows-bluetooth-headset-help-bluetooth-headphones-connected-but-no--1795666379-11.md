---
title: "Windows 11 Bluetooth Headset Connected but Silent: Resolve the Audio Output Glitch"
description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output without reinstalling drivers."
seo_title: "Bluetooth Headphones Connected but No Sound Windows 11: Fix"
seo_description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output without reinstalling drivers."
keywords:
  - "bluetooth headphones connected but no sound windows 11"
date: 2026-12-14T09:14:05+08:00
publishDate: 2026-12-14T09:14:05+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC, your Bluetooth headset shows as connected, but the output device stays silent—no music, no system sounds, nothing.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Check the active output device
Open Settings > System > Sound. Under Output, confirm your headset is selected. If it's not listed, click the arrow next to the current device and choose your headset. If it is listed but still silent, click it and check the volume slider—make sure it's not at zero or muted. Also, right-click the speaker icon in the taskbar, open Volume mixer, and verify the headset isn't muted per-app.

## Inspect the Bluetooth device properties
Go to Settings > Bluetooth & devices > Devices. Find your headset, click the three-dot menu, and select Properties. Under the Services tab, ensure "Audio sink" or "Handsfree Telephony" is checked. If you see two entries for the same headset (e.g., "Headset" and "Speakers"), set the one labeled "Speakers" or "Stereo" as default in Sound settings. Unchecking Handsfree Telephony can sometimes resolve conflicts—if it does, note that you may lose microphone functionality.

## Run the audio troubleshooter
Go to Settings > System > Sound > Troubleshoot. Select your output device and follow the prompts. The troubleshooter often detects and fixes service glitches automatically. If it reports "No issues found," proceed to the verification test.

## Verification test
Play a short system sound (Settings > System > Sound > More sound settings > Sounds tab) and watch the volume meter in Volume mixer. If the meter moves but you hear nothing, the issue is likely the headset's own volume or a hardware fault. If the meter doesn't move, the output device isn't receiving audio—recheck the default device selection.

## Rollback and recovery
If you recently changed audio settings or installed updates, use System Restore to revert to a previous point. Alternatively, unpair the headset (Settings > Bluetooth & devices > Devices > Remove device), then re-pair it. This clears corrupted pairing data without affecting other devices.

If the **bluetooth headphones connected but no sound windows 11** problem persists after these steps, [ask for help](/#consult) for a guided diagnosis.
