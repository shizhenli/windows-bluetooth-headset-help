---
title: "Windows 11 Bluetooth Audio Stuttering: Stop the Drops During Playback"
description: "Stop Bluetooth audio cutting in and out on Windows 11 while media plays. Follow focused checks for power, drivers, and interference, then verify with a test."
seo_title: "Windows Bluetooth Audio Stuttering: Fix Drops During Playback"
seo_description: "Stop Bluetooth audio cutting in and out on Windows 11 while media plays. Follow focused checks for power, drivers, and interference, then verify with a test."
keywords:
  - "windows bluetooth audio stuttering"
date: 2026-11-28T22:27:57+08:00
publishDate: 2026-11-28T22:27:57+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Bluetooth headset stays connected, but the audio cuts in and out while a song or video is playing on your Windows 11 PC.

## Check power and interference first
Open Settings > System > Power & battery and set Power mode to Best performance. Then open Device Manager, expand Bluetooth, right-click your adapter, choose Properties > Power Management, and clear "Allow the computer to turn off this device to save power." Click OK. If the headset is more than a few feet from the PC or near a USB 3.0 hub or Wi-Fi router, move it closer and retest. These changes reduce the most common cause of **windows bluetooth audio stuttering** during playback.

## Reset the audio and Bluetooth stack
In Device Manager, expand Sound, video and game controllers, right-click your Bluetooth audio device, and select Uninstall device. Do not check "Delete the driver software." Restart the PC; Windows reinstalls the driver. Next, go to Settings > Bluetooth & devices > Devices, remove the headset, then pair it again. After pairing, open Settings > System > Sound and confirm the headset is selected as both output and input.

## Verify with a controlled test
Play a local audio file for two minutes with no other Bluetooth devices active. If the drops stop, the fix worked. If they continue, roll back any recent Bluetooth or audio driver update in Device Manager > Properties > Driver > Roll Back Driver, or use System Restore to return to a point before the issue began.

If the audio still cuts out after these steps,

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) with your adapter model and Windows build.
