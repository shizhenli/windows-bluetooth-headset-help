---
title: "Windows 11 Bluetooth Headset: Fix 'Microphone Not Available' When Apps Can't Select It"
description: "Fix the Windows 11 'microphone not available' error with a Bluetooth headset when audio output works but apps can't select the mic. Step-by-step checks and verification."
seo_title: "Windows 11 Bluetooth Headset: Fix 'Microphone Not Available' When Apps Can't Select It"
seo_description: "Fix the Windows 11 'microphone not available' error with a Bluetooth headset when audio output works but apps can't select the mic. Step-by-step checks and verification."
keywords:
  - "windows microphone not working bluetooth"
date: 2026-12-11T11:12:16+08:00
publishDate: 2026-12-11T11:12:16+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but every app says the microphone is not available and won't let you select it—this is a classic handshake problem between Windows and the headset's mic profile.

## Check the input device and its status

Open Settings > System > Sound > Input. Under Choose a device for speaking, confirm your headset appears. If it does, click it and check the Input volume slider and the Test your microphone meter. If the meter stays flat while you speak, Windows sees the device but isn't receiving audio. If the headset is missing entirely, skip to the next section.

## Force the headset's microphone profile

Bluetooth headsets often expose two profiles: stereo output and a hands-free mic. Windows may keep the mic profile disabled. Go to Control Panel > Hardware and Sound > Devices and Printers, right-click your headset, choose Properties > Services, and tick Hands-free Telephony if it's unchecked. Then in Settings > Bluetooth & devices > Devices, remove the headset, put it in pairing mode, and re-add it. This refreshes the profile list.

## Verify with a clean test

Open Voice Recorder and record five seconds. Play it back. If you hear your voice, the mic is live. If not, return to Sound > Input, set the headset as default, and test again. This isolates whether the issue is app-specific or system-wide.

## Rollback note

If re-pairing makes things worse, open Device Manager > Bluetooth, right-click the headset entry, and choose Uninstall device, then restart and pair again. This restores the previous working state if a driver update caused the failure.

If the meter still won't move, this **windows microphone not working bluetooth** case may need a deeper profile reset—

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) and we'll walk through it.
