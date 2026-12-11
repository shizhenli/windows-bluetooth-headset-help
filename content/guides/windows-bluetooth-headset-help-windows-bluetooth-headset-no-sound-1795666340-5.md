---
title: "Windows Bluetooth Headset No Sound: Fix the Connected but Silent Issue"
description: "Windows 11 shows your Bluetooth headset connected but there's no sound. Follow these focused checks to restore audio output."
seo_title: "Windows Bluetooth Headset No Sound: Fix the Connected but Silent Issue"
seo_description: "Windows 11 shows your Bluetooth headset connected but there's no sound. Follow these focused checks to restore audio output."
keywords:
  - "windows bluetooth headset no sound"
date: 2026-12-11T09:14:01+08:00
publishDate: 2026-12-11T09:14:01+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Windows 11 PC shows the Bluetooth headset connected, but the output device stays silent.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## Confirm the active output device
Open Settings > System > Sound. Under Output, select your Bluetooth headset. If it is already selected, click it and check that the volume slider is not at zero and the mute icon is not active. Then play a short system sound. If you hear it, the headset is working and the original app may be using a different device. If you hear nothing, continue below.

## Check the headset's two Windows profiles
In the same Sound settings, open All sound devices and find your headset. Windows often lists two entries: one for stereo output and one for hands-free (microphone) use. Set the stereo entry as the default output. If the hands-free entry is selected, audio can route to the microphone profile and stay silent. After switching, play the test sound again. If sound returns, the issue was the selected profile.

## Run the audio troubleshooter
Go to Settings > System > Sound > Troubleshoot common sound problems. Select your Bluetooth headset when prompted. Read the result carefully: if it reports that the device is disabled or the driver needs restarting, apply the suggested fix. If it finds no problem, the issue is likely the Bluetooth link itself.

## Re-pair the headset
Remove the headset in Settings > Bluetooth & devices, then pair it again. This clears a stale connection that can cause the **windows bluetooth headset no sound** symptom. After re-pairing, set the stereo output as default and test again.

## Verification test
Play a known audio file or use the Sound settings test tone. Confirm the level meter moves and you hear sound in the headset. If it stays silent, [ask for help](/#consult).

## Rollback note
If re-pairing makes things worse, return to Bluetooth & devices, remove the headset, and re-add it using the previous pairing method. Your original settings will be restored.
