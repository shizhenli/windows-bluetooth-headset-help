---
title: "Windows 11: Bluetooth Headset Connected but Silent — Check Output and Mic"
description: "Fix Windows 11 Bluetooth headset connected but no sound by checking the output device, mic, and running a quick verification test. Step-by-step technician advice."
seo_title: "Windows Bluetooth Headset Connected but No Sound: Check Output and Mic"
seo_description: "Fix Windows 11 Bluetooth headset connected but no sound by checking the output device, mic, and running a quick verification test. Step-by-step technician advice."
keywords:
  - "Windows Bluetooth Headset Connected but No Sound: Check Output and Mic"
date: 2026-12-12T09:20:22+08:00
publishDate: 2026-12-12T09:20:22+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You've paired your Bluetooth headset, Windows 11 says it's connected, but the earpieces stay silent — let's walk through a controlled check of output and mic before you change any settings.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Confirm the active output device
Open Settings > System > Sound. Under Output, select your Bluetooth headset. If it isn't listed, click Add device and pair it again. Then look at the volume slider: if it's at 0 or muted, raise it. Click the headset entry and check that it shows as the default device. If Windows lists two entries for the same headset (often "Stereo" and "Hands-Free"), choose Stereo for playback.

## Check the microphone path
Still in Sound, scroll to Input and select your headset's microphone. Speak normally and watch the input level bar. If the bar doesn't move, click Device properties and confirm the mic isn't disabled. A flat bar means Windows isn't receiving audio from the headset mic — note that before moving on.

## Run a verification test
Play a short local audio file. If you hear it, output is fixed. Then open Voice Recorder and record five seconds; play it back. Hearing your voice confirms both output and mic. If playback is silent but the input bar moved during recording, the issue is output-only.

## Rollback note
If you changed the default device or disabled enhancements, return to Sound and reselect the original device. If audio worked before a driver update, open Device Manager > Bluetooth, right-click the headset, choose Properties > Driver > Roll back.

If these checks leave you stuck at the same **Windows Bluetooth Headset Connected but No Sound: Check Output and Mic** stage, [ask for help](/#consult) and include your Sound panel screenshot.
