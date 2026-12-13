---
title: "Bluetooth Headset Mic Not Selectable in Windows 11: Resolve the 'Microphone Not Available' Error"
description: "Fix the 'microphone not available' error in Windows 11 when your Bluetooth headset mic won't appear in apps, even though audio output works. Step-by-step diagnosis and recovery."
seo_title: "Bluetooth Headset Mic Not Selectable in Windows 11: Resolve the 'Microphone Not Available' Error"
seo_description: "Fix the 'microphone not available' error in Windows 11 when your Bluetooth headset mic won't appear in apps, even though audio output works. Step-by-step diagnosis and recovery."
keywords:
  - "bluetooth headset microphone not working windows 11"
date: 2026-12-13T09:13:58+08:00
publishDate: 2026-12-13T09:13:58+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're in a meeting, your Bluetooth headset plays sound fine, but when you open the microphone dropdown in an app, the headset mic isn't listed or shows as 'not available.' This is a common **bluetooth headset microphone not working windows 11** issue, and it usually comes down to Windows treating the headset as two separate devices: one for output (stereo) and one for input (hands-free).

## Check Which Microphone Windows Sees

Open Settings > System > Sound > Input. Under 'Choose your input device,' look for your headset. If it's missing, click 'Manage sound devices' and see if the headset microphone is listed but disabled. If it appears as 'Not plugged in' or 'Disabled,' right-click and enable it. If it's not listed at all, proceed to the next check.

## Verify the Hands-Free Profile Is Active

In Control Panel > Hardware and Sound > Devices and Printers, right-click your headset and choose Properties > Services. Make sure 'Handsfree Telephony' is checked. If it's unchecked, check it and click Apply. This enables the microphone input path. If the checkbox is grayed out, uncheck it, click OK, then reopen and recheck it.

## Run a Verification Test

After enabling the microphone, go back to Settings > System > Sound > Input and speak into the headset. The input level bar should move. If it does, open your app (e.g., Teams or Zoom) and confirm the headset mic is selectable. If the bar stays flat, try a different USB Bluetooth adapter or re-pair the headset.

## Rollback if Something Breaks

If enabling Handsfree Telephony causes audio output to drop or stutter, return to the Services tab and uncheck it. Then re-pair the headset: Settings > Bluetooth & devices > Remove device, then add it again. This restores the previous state.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If the microphone still isn't available after these steps, [ask for help](/#consult) for a focused diagnosis.
