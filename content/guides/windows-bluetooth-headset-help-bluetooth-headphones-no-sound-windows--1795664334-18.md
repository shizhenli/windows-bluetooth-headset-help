---
title: "Bluetooth Headphones No Sound Windows 11: Diagnose the Silent Output"
description: "Windows 11 shows your Bluetooth headset connected but silent. Follow these focused checks to restore sound without reinstalling drivers."
seo_title: "Bluetooth Headphones No Sound Windows 11: Fix Silent Output"
seo_description: "Windows 11 shows your Bluetooth headset connected but silent. Follow these focused checks to restore sound without reinstalling drivers."
keywords:
  - "bluetooth headphones no sound windows 11"
date: 2026-12-05T09:13:26+08:00
publishDate: 2026-12-05T09:13:26+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Bluetooth headset shows as connected in Windows 11, but the output device stays silent, and you want to fix the **bluetooth headphones no sound windows 11** problem without guessing.

## Check the active output device

Open Settings > System > Sound. Under Output, confirm your headset is selected. If it is not listed, click Add device and pair it again. If it is listed but marked as Disabled, click it and choose Allow. Then play a short system sound. If you hear it, the issue was the selected output; if not, continue.

## Confirm the headset is not in hands-free mode

In the same Sound settings, open More sound settings > Playback. Look for two entries for your headset: one Stereo and one Hands-Free. Right-click the Stereo entry and choose Set as Default Device. The Hands-Free entry is for calls only and often carries no media audio. Play a test sound again. If sound returns, you have isolated the mode mismatch.

## Run the audio troubleshooter

Go to Settings > System > Sound > Troubleshoot. Select your headset when prompted. The troubleshooter may restart the audio service. After it finishes, play a test sound. If it reports that the device is in use or muted, note the exact message and check the headset's own mute switch or volume wheel.

## Verification test

Play a local audio file and watch the volume mixer. If the meter moves but you hear nothing, the headset is receiving audio but its speakers are muted or powered off. If the meter stays flat, Windows is not routing audio to the device.

## Rollback and recovery

If a recent driver or Windows update caused the silence, open Device Manager > Bluetooth, right-click your headset adapter, and choose Properties > Driver > Roll Back Driver. If Roll Back is grayed out, use System Restore to a point before the change. Re-pair the headset afterward.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If these steps do not restore sound, [ask for help](/#consult) with your exact Sound settings and Device Manager entries.
