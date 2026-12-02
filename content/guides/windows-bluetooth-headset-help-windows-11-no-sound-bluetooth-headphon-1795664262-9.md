---
title: "Windows 11 Bluetooth Headset Connected but Silent: Reset the Audio Endpoint"
description: "Fix Windows 11 no sound Bluetooth headphones when the headset shows connected but the output stays silent. Follow a focused endpoint reset and verification test."
seo_title: "Windows 11 No Sound Bluetooth Headphones: Reset the Audio Endpoint"
seo_description: "Fix Windows 11 no sound Bluetooth headphones when the headset shows connected but the output stays silent. Follow a focused endpoint reset and verification test."
keywords:
  - "windows 11 no sound bluetooth headphones"
date: 2026-12-02T09:13:23+08:00
publishDate: 2026-12-02T09:13:23+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC, your Bluetooth headset shows connected, but the output device stays silent. Before you reinstall anything, complete this controlled endpoint reset so you can tell whether Windows is routing audio to the wrong device or the Bluetooth audio service is stuck.

## Confirm the active output endpoint

Open Settings > System > Sound. Under Output, select your Bluetooth headset. If it is not listed, click the arrow next to the current device and choose it. Then play a short local audio file. If the volume meter beside the headset moves but you hear nothing, Windows is sending audio and the fault is in the headset or its connection. If the meter stays flat, continue below.

## Restart the Bluetooth audio endpoint

Open Device Manager and expand Audio inputs and outputs. Right-click your headset's output entry and choose Disable device, wait five seconds, then right-click and choose Enable device. Next, open Settings > Bluetooth & devices > Devices, remove the headset, then pair it again. This clears a stale endpoint that can cause **windows 11 no sound bluetooth headphones** even while the status says connected.

## Verification test

After re-pairing, return to Sound settings, set the headset as the default output, and play the same local file. You should hear audio and see the meter respond. If sound returns, the endpoint reset worked. If it stays silent, test the headset on another device to rule out the hardware.

## Rollback note

If disabling the device leaves no output at all, re-enable it in Device Manager before changing anything else. For a guided diagnosis,

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult).
