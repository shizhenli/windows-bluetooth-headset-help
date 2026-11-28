---
title: "Bluetooth Headset Mic Not Detected: Fix Windows 11 Selection"
description: "Apps can't select your Bluetooth headset microphone even though audio output works? Follow these focused checks to resolve the 'microphone is not available' error on Windows 11."
seo_title: "Bluetooth Headset Mic Not Detected on Windows 11: Fix Selection"
seo_description: "Apps can't select your Bluetooth headset microphone even though audio output works? Follow these focused checks to resolve the 'microphone is not available' error on Windows 11."
keywords:
  - "bluetooth headset mic not detected"
date: 2026-11-28T22:27:57+08:00
publishDate: 2026-11-28T22:27:57+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but apps still can't find the microphone and you're stuck at the microphone is not available step.

## Check the input device and its status

Open Settings > System > Sound > Input. Confirm your headset appears in the list. Select it and look at the input level meter: speak and watch for movement. If the meter stays flat, the mic is not being captured. Click Device properties and verify the device status reads 'This device is working properly.' If it shows an error code, note it before continuing.

## Confirm app-level permission

Go to Settings > Privacy & security > Microphone. Ensure 'Microphone access' is on and 'Let apps access your microphone' is on. Scroll to the specific app and toggle it on. Many apps cannot select the headset microphone until this permission is granted, even when output works.

## Re-pair the headset cleanly

In Settings > Bluetooth & devices, remove the headset, then re-add it. After reconnecting, return to Sound > Input and reselect the headset. This clears a stale profile that often causes the **bluetooth headset mic not detected** symptom.

## Verification test

Open Voice Recorder or Sound Settings and speak into the mic. The input meter should move and playback should capture your voice. If it does, the issue is resolved.

## Rollback note

If re-pairing makes things worse, use Device Manager to roll back the Bluetooth adapter driver, or reinstall the previous driver version. Reboot and retest.

If the meter still stays flat,

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) with your device status and error code.
