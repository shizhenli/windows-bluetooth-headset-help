---
title: "Bluetooth Headset Mic Not Detected in Apps on Windows 11: Fix the Selection Failure"
description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though output works? Follow these focused checks to restore microphone availability."
seo_title: "Bluetooth Headset Mic Not Detected by Apps on Windows 11"
seo_description: "Apps can't select your Bluetooth headset microphone on Windows 11 even though output works? Follow these focused checks to restore microphone availability."
keywords:
  - "bluetooth headset mic not detected"
date: 2026-12-15T11:13:11+08:00
publishDate: 2026-12-15T11:13:11+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but apps still can't select the headset microphone. Let's walk through a controlled diagnosis.

## Confirm Windows sees the microphone

Open Settings > System > Sound > All sound devices. Under Input devices, look for your headset. If it's missing, the **bluetooth headset mic not detected** issue is at the driver or pairing level. If it's listed but shows "Not plugged in" or disabled, proceed to the next check.

## Check device properties and privacy

In the same Input devices list, click your headset and verify it isn't disabled. Then go to Settings > Privacy & security > Microphone and ensure microphone access is on for your apps. If access is off, apps will show the microphone as unavailable even when Windows lists it.

## Set the input device explicitly

Go to Settings > System > Sound > Input and select your headset as the default input. Some apps ignore the Windows default, so also open the app's own audio settings and choose the headset microphone there. If the app still shows no microphone, close and reopen it.

## Verification test

Open Sound Recorder or Voice Recorder and record a short clip. Play it back. If you hear your voice, the microphone is now available to apps. If the recording is silent or the app reports no input device, the issue persists.

## Rollback and recovery

If you recently updated or reinstalled the Bluetooth driver, open Device Manager, right-click the headset under Audio inputs and outputs, and choose Properties > Driver > Roll Back Driver. If rollback isn't available, remove the headset from Settings > Bluetooth & devices, then pair it again.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If these steps don't restore the microphone, [Ask for help](/#consult) with your Windows build and headset model so we can narrow it down.
