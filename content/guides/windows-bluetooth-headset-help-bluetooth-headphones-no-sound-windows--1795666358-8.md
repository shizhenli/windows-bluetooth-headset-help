---
title: "Windows 11 Bluetooth Headset Connected but Silent: Resolve the No-Sound State"
description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
seo_title: "Bluetooth Headphones No Sound Windows 11: Fix Connected but Silent"
seo_description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
keywords:
  - "bluetooth headphones no sound windows 11"
date: 2026-12-12T11:19:54+08:00
publishDate: 2026-12-12T11:19:54+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Bluetooth headset shows as connected in Windows 11, but the output device stays silent, leaving you stuck before any controlled diagnosis. This article walks through one specific failure: the headset is paired and connected, yet Windows routes audio to a different endpoint or keeps the Bluetooth output muted. Follow these steps in order and stop when sound returns.

## Confirm the active output endpoint
Open Settings > System > Sound. Under Output, check which device is selected. If your headset is not listed, click the arrow next to the current device and choose the Bluetooth headset. If it is listed but grayed out, right-click it and select Set as default. Result interpretation: a checkmark or “Default” label means Windows is now sending audio to the headset. No checkmark means another device, such as HDMI or speakers, still owns the stream.

## Check the headset’s own volume and mute state
With the headset selected, open the volume mixer from the taskbar. Confirm the headset slider is above zero and not muted. Many Bluetooth headsets also have a physical mute switch or touch control; verify it is off. If the slider moves but stays silent, proceed to the next check.

## Run the built-in audio test
In Settings > System > Sound, select the headset and click Test under Output. You should hear a tone in both ears. If the test tone plays, the endpoint works and the original app may need a restart. If no tone plays, the issue is at the Windows-to-headset link.

## Roll back a recent change
If sound worked before a recent update or pairing change, open Settings > Bluetooth & devices > Devices, remove the headset, then pair it again. This resets the endpoint without affecting other devices.

If these steps do not restore audio, the remaining cause may be a corrupted Bluetooth profile.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) for a guided diagnosis of your **bluetooth headphones no sound windows 11** situation.
