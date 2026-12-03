---
title: "Bluetooth Microphone Not Working Windows: Fix 'Microphone Not Available' When Output Works"
description: "Fix the 'microphone is not available' error on Windows 11 when your Bluetooth headset plays audio but apps can't select its mic. Step-by-step checks and a verification test."
seo_title: "Bluetooth Microphone Not Working Windows: Fix 'Microphone Not Available' When Output Works"
seo_description: "Fix the 'microphone is not available' error on Windows 11 when your Bluetooth headset plays audio but apps can't select its mic. Step-by-step checks and a verification test."
keywords:
  - "bluetooth microphone not working windows"
date: 2026-12-02T11:12:50+08:00
publishDate: 2026-12-02T11:12:50+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset that plays audio fine, but every app says the microphone is not available. Let's walk through a controlled diagnosis to get that mic selectable again.

## Confirm the headset exposes a microphone endpoint

Open Settings > System > Sound > More sound settings (or right-click the speaker icon > Sounds). In the Recording tab, look for your headset. If you only see 'Stereo Mix' or the built-in mic, Windows hasn't enumerated the headset mic. Right-click the empty area and tick 'Show Disabled Devices' and 'Show Disconnected Devices'. If the headset mic appears greyed out, right-click it and choose Enable. If it still doesn't appear, the headset is likely in output-only mode or the mic is muted at the hardware level—check the headset's mute switch or boom arm.

## Check the input device and privacy gate

In Settings > System > Sound, under Input, select your headset from the dropdown. Then go to Settings > Privacy & security > Microphone and confirm 'Microphone access' is on and 'Let apps access your microphone' is enabled for the app you're using. If the app isn't listed, it can't capture audio—this is a common cause of the **bluetooth microphone not working windows** error.

## Verify with a clean test

Open Voice Recorder and record five seconds while speaking. Play it back. If you hear your voice, the endpoint is working; if the meter stays flat, return to the Recording tab, open the headset's Properties > Levels, and raise the microphone level. Also check the Advanced tab and untick 'Allow applications to take exclusive control' if another app is holding the device.

## Rollback note

If changes make output worse, reopen Sound settings and set your previous default devices back, then re-enable 'Allow applications to take exclusive control'. For persistent enumeration issues, remove the headset in Settings > Bluetooth & devices, then pair it again.

If the mic still won't appear after these checks, [ask for help](/#consult) with your Sound panel screenshots.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")
