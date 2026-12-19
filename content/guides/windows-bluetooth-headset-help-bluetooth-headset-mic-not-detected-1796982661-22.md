---
title: "Bluetooth Headset Mic Not Detected on Windows 11: Fix the 'Microphone Not Available' Error"
description: "Fix the Windows 11 'microphone not available' error when your Bluetooth headset mic is not detected. Step-by-step checks, verification, and rollback."
seo_title: "Bluetooth Headset Mic Not Detected on Windows 11: Fix 'Microphone Not Available'"
seo_description: "Fix the Windows 11 'microphone not available' error when your Bluetooth headset mic is not detected. Step-by-step checks, verification, and rollback."
keywords:
  - "bluetooth headset mic not detected"
date: 2026-12-19T09:14:10+08:00
publishDate: 2026-12-19T09:14:10+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're using a Bluetooth headset on a Windows 11 PC, audio output works, but apps can't select the headset microphone and you're stuck at the microphone is not available step. Let's run a controlled diagnosis before changing anything.

## Confirm the headset exposes a microphone profile

Open Settings > Bluetooth & devices > Devices and select your headset. Under Audio, check whether a Hands-Free or Headset entry appears alongside Stereo. If only Stereo is listed, the mic profile isn't active. Remove the device, pair it again, and confirm the headset is in a mode that enables its mic (some headsets disable it during high-quality playback).

## Check Windows microphone access and input selection

Go to Settings > Privacy & security > Microphone. Ensure Microphone access and Let apps access your microphone are on, and that the specific app is allowed. Then open Settings > System > Sound > Input and select your headset's Hands-Free microphone. If it's absent from the list, the profile from step one is still missing. This is the most common reason a **bluetooth headset mic not detected** issue persists even when output works.

## Verify with a real test

Open Voice Recorder or Settings > System > Sound > Input and speak while watching the input level. A moving meter confirms the mic is live. Then test the same app that failed earlier and confirm it can now select the headset microphone.

## Rollback note

If you changed privacy settings or removed and re-paired the device, reverse only the last change if the mic still fails: re-enable the previous privacy toggle or re-pair once more. Keep a note of your original input device so you can restore it.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If the Hands-Free profile never appears, [Ask for help](/#consult) with your headset model and Windows build.
