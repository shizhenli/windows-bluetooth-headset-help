---
title: "Windows 11: Apps Can't See Bluetooth Headset Mic (Fix)"
description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though audio output works? Follow these focused steps to fix the 'microphone not available' error."
seo_title: "Bluetooth Headset Microphone Not Working Windows 11: Fix 'Mic Not Available'"
seo_description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though audio output works? Follow these focused steps to fix the 'microphone not available' error."
keywords:
  - "bluetooth headset microphone not working windows 11"
date: 2026-12-05T11:12:56+08:00
publishDate: 2026-12-05T11:12:56+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but when you open an app's microphone settings, the headset mic isn't listed or can't be selected—stuck at the "microphone is not available" step. Let's fix that specific issue with a controlled diagnosis.

## Check if Windows sees the headset microphone

Open Settings > System > Sound > All sound devices. Under Input devices, look for your headset. If it's missing, Windows isn't exposing the mic. If it's listed but shows "Not plugged in" or "Disabled," that's your clue. Click the device and ensure it's enabled. Also check Device Manager under Audio inputs and outputs—look for your headset mic and see if it has a warning icon. A yellow triangle means a driver problem; a missing entry means the mic isn't enumerated.

## Verify Bluetooth profile and privacy settings

Go to Settings > Bluetooth & devices > Devices > your headset > More options. Ensure "Allow apps to use this device" is on. Then check Settings > Privacy & security > Microphone: turn on "Microphone access" and "Let apps access your microphone." If either is off, apps can't select the mic even though output works. This is a common cause of **bluetooth headset microphone not working windows 11** when audio output is fine.

## Verification test

Open Sound Settings > Input > your headset mic and speak—watch the input level bar. If it moves, the mic works. Then test in an app like Voice Recorder. If the bar doesn't move, proceed to rollback/recovery.

## Rollback/recovery note

If you recently updated the Bluetooth driver, roll it back: Device Manager > Bluetooth > your adapter > Properties > Driver > Roll Back Driver. If no rollback is available, uninstall the device and restart to reinstall the default driver. This restores the previous working state.

Still stuck?

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) for a guided diagnosis.
