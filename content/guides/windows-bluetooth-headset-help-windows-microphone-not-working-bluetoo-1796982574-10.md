---
title: "Windows 11 Bluetooth Headset Mic Missing in Apps: Hands-Free Device Fix"
description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though sound plays? Follow this focused fix to restore the Hands-Free device and get the mic available again."
seo_title: "Windows Microphone Not Working Bluetooth: Fix Missing Headset Mic in Apps"
seo_description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though sound plays? Follow this focused fix to restore the Hands-Free device and get the mic available again."
keywords:
  - "windows microphone not working bluetooth"
date: 2026-12-17T09:13:59+08:00
publishDate: 2026-12-17T09:13:59+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You are on a Windows 11 PC with a Bluetooth headset, audio output works, but every app's microphone list skips the headset and shows "microphone is not available."

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Check the Hands-Free device first
Open Settings > Bluetooth & devices > Devices. Find your headset and open it. Under Services, confirm Hands-Free Telephony is checked. If it is unchecked, check it, wait 10 seconds, and reconnect the headset. Expected result: a second device entry appears, usually named your headset Hands-Free. If no Hands-Free entry appears, the headset is in a playback-only profile; power it off, power it on, and reconnect.

## Confirm Windows sees the mic
Open Settings > System > Sound > All sound devices. Look for your headset Hands-Free under Input. Select it and speak. If the input level bar moves, the mic works and the problem is app-side. If the Hands-Free entry is absent, go to Control Panel > Hardware and Sound > Devices and Printers, right-click the headset, choose Properties > Services, and enable Hands-Free Telephony there.

## Reset the Bluetooth stack
If the entry is still missing, remove the headset in Settings > Bluetooth & devices, restart the PC, then pair it again. After pairing, recheck Services. This clears stale profiles that cause **windows microphone not working bluetooth** symptoms.

## Verification test
Open Voice Recorder, set the input to the Hands-Free device, and record five seconds. Play it back. Clear audio confirms the mic is available. Then reopen the app that failed and select the same device.

## Rollback note
If the mic disappears again after a Windows or driver update, roll back the Bluetooth driver in Device Manager > Bluetooth > Properties > Driver > Roll Back Driver, then reconnect.

If the Hands-Free device never appears, [Ask for help](/#consult) with your headset model and Windows build.
