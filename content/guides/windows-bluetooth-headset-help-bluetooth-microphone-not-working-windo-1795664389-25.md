---
title: "Bluetooth Microphone Not Working Windows: Resolve 'Microphone Is Not Available' Before Diagnosing"
description: "Apps can't select your Bluetooth headset microphone even though audio output works? Follow these targeted checks to resolve the 'microphone is not available' error on Windows 11."
seo_title: "Bluetooth Microphone Not Working Windows: Resolve 'Microphone Is Not Available' Before Diagnosing"
seo_description: "Apps can't select your Bluetooth headset microphone even though audio output works? Follow these targeted checks to resolve the 'microphone is not available' error on Windows 11."
keywords:
  - "bluetooth microphone not working windows"
date: 2026-12-09T09:14:12+08:00
publishDate: 2026-12-09T09:14:12+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but every app says the microphone is not available—and you haven't yet run a controlled diagnosis. Let's fix that specific dead end.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Confirm the microphone is enabled in Sound settings

Open Settings > System > Sound > All sound devices. Find your headset under Input devices. If it's missing entirely, the headset is connected only as an output device—re-pair it (remove device, then add it again). If it appears but shows Disabled, click it and set it to Allow. Result interpretation: if the device is listed and allowed but apps still can't select it, move to the next check.

## Check app-level microphone permissions

Go to Settings > Privacy & security > Microphone. Ensure Microphone access is on and that the specific app (e.g., your meeting or voice chat app) is allowed. Then open the app's own audio settings and manually choose the headset microphone rather than "Default." If the app lists the headset but selection fails, the problem is likely the Bluetooth Hands-Free profile not activating.

## Force the Hands-Free profile

In Control Panel > Devices and Printers, right-click your headset > Properties > Services tab. Confirm Hands-Free Telephony is checked. If it was unchecked, check it, apply, and reconnect the headset. This is the most common cause of a **bluetooth microphone not working windows** scenario where output works but input never appears.

## Verification test

Open Settings > System > Sound > Input, select your headset, and speak—watch the input level bar. Then test in Voice Recorder. If the bar moves and recording plays back, the microphone is restored.

## Rollback note

If checking Hands-Free Telephony breaks audio output, return to the Services tab and uncheck it, then reconnect. For persistent profile conflicts, [ask for help](/#consult).
