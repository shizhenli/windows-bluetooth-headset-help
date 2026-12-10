---
title: "Bluetooth Headset Mic Not Detected: Fix the Microphone Not Available Error on Windows 11"
description: "Fix the Windows 11 error where your Bluetooth headset microphone is not detected even though audio output works. Step-by-step checks and verification."
seo_title: "Bluetooth Headset Mic Not Detected on Windows 11: Fix Microphone Not Available"
seo_description: "Fix the Windows 11 error where your Bluetooth headset microphone is not detected even though audio output works. Step-by-step checks and verification."
keywords:
  - "bluetooth headset mic not detected"
date: 2026-12-10T09:09:39+08:00
publishDate: 2026-12-10T09:09:39+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You are on a Windows 11 PC with a Bluetooth headset, audio plays fine, but apps show the microphone is not available and cannot select the headset mic. This points to a detection or privacy issue, not a broken headset.

## Check Windows microphone privacy and app access

Open Settings > Privacy & security > Microphone. Confirm Microphone access is on and Let apps access your microphone is on. Under Let desktop apps access your microphone, make sure the toggle is on. If it is off, apps cannot see any microphone, including your headset. Turn it on, then close and reopen the app you are testing.

## Confirm the headset exposes a microphone endpoint

Go to Settings > System > Sound > All sound devices. Under Input devices, look for your headset name. If it is missing, the headset has not registered its microphone profile. Remove the headset in Settings > Bluetooth & devices, then pair it again. During pairing, accept any prompt about hands-free or headset service. After reconnecting, return to All sound devices and check whether the headset now appears under Input devices. If it still does not appear, the headset may be in a mode that disables the mic; check its manual for a mute switch or a button that enables the microphone.

## Run a verification test

Open Settings > System > Sound > Input. Select your headset microphone and speak. Watch the input level bar; it should move. If the bar stays flat, the system is not receiving audio. This is the same symptom as a **bluetooth headset mic not detected** condition, so treat it as a detection problem rather than a volume problem.

## Rollback and recovery

If a recent driver or Windows update caused this, open Device Manager, expand Audio inputs and outputs, right-click your headset microphone, and choose Properties > Driver > Roll Back Driver. If rollback is unavailable, uninstall the device and restart the PC so Windows reinstalls it. Re-pair the headset afterward.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If these checks do not restore the microphone, [ask for help](/#consult) with your Windows build and headset model.
