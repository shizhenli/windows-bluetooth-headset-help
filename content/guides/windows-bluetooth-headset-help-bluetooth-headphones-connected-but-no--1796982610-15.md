---
title: "Why Windows 11 Shows Your Bluetooth Headset Connected but Still Plays No Sound"
description: "Windows 11 says your Bluetooth headset is connected, but the output stays silent. Follow these focused checks to restore sound without reinstalling drivers."
seo_title: "Bluetooth Headphones Connected but No Sound Windows 11: Quick Fix"
seo_description: "Windows 11 says your Bluetooth headset is connected, but the output stays silent. Follow these focused checks to restore sound without reinstalling drivers."
keywords:
  - "bluetooth headphones connected but no sound windows 11"
date: 2026-12-18T09:14:04+08:00
publishDate: 2026-12-18T09:14:04+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You are on a Windows 11 PC with a Bluetooth headset and microphone, and the headset shows as connected, yet the output device stays silent.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Check the active output device
Open Settings > System > Sound. Under Output, confirm the selected device is your Bluetooth headset, not speakers or a monitor. If the headset appears twice, choose the one labeled Headphones or Stereo. Result: if the volume meter moves during playback but you hear nothing, the wrong endpoint is active. Switch it and test again.

## Confirm the headset is not in a call-only profile
In the same Sound settings, open the headset's properties and check that the output format is not set to a hands-free or communications-only mode. Result: if only a Hands-Free profile is listed, Windows is routing audio to the microphone path. Disable the Hands-Free Telephony service for that device in Control Panel > Devices and Printers, then reconnect.

## Run the audio troubleshooter
Go to Settings > System > Sound > Troubleshoot. Let it detect and apply fixes. Result: if it reports that the audio service was restarted or the device was reset, reconnect the headset and verify sound.

## Verification test
Play a short local audio file at 30% volume. If you hear it, the fix holds. If not, open Device Manager, expand Bluetooth, right-click the headset adapter, and select Uninstall device. Restart the PC and pair the headset again.

## Rollback note
If sound breaks after a Windows update, use Settings > Windows Update > Update history > Uninstall updates to remove the most recent quality update, then retest.

If the **bluetooth headphones connected but no sound windows 11** symptom persists after these steps, [Ask for help](/#consult).
