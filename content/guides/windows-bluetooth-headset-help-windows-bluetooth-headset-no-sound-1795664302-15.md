---
title: "Windows Bluetooth Headset Connected but No Sound: A Focused Fix"
description: "Your Bluetooth headset shows connected in Windows 11 but stays silent. Follow these focused checks to restore sound, with a verification test and rollback note."
seo_title: "Windows Bluetooth Headset No Sound: Fix Connected but Silent"
seo_description: "Your Bluetooth headset shows connected in Windows 11 but stays silent. Follow these focused checks to restore sound, with a verification test and rollback note."
keywords:
  - "windows bluetooth headset no sound"
date: 2026-12-04T11:13:33+08:00
publishDate: 2026-12-04T11:13:33+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Windows 11 PC shows the Bluetooth headset connected, but no sound comes out of it. Let's walk through a controlled check of the output path before changing anything else.

## Confirm the active output device

Open Settings > System > Sound. Under Output, select your Bluetooth headset. If it is not listed, click the arrow next to it to expand and choose the stereo option, not the hands-free option. The hands-free entry is for calls and often carries no media audio. After selecting the stereo entry, play a short system sound. If you hear it, the device selection was the issue. If you still hear nothing, continue.

## Check the volume and mute state

With the headset selected, open the volume mixer and confirm the master volume is above zero and not muted. Also check the physical volume wheel on the headset itself. A common cause of **windows bluetooth headset no sound** is a muted mixer channel or a headset wheel turned down. If the meter moves during playback but you hear nothing, the audio is reaching Windows but not the headset.

## Run the audio troubleshooter

Go to Settings > System > Sound > Troubleshoot common sound problems. Select your headset when prompted. Read the result: if it says the device is disabled or the format is unsupported, apply the suggested fix. If it reports no problem found, move to the verification test.

## Verification test

Play a known audio file and watch the volume meter in the mixer. If the meter moves and the headset stays silent, disconnect and reconnect the headset once, then retest. If sound returns, the connection state was stale.

## Rollback note

If a change made things worse, return to Settings > System > Sound and reselect the previous output device. You can also remove the headset under Bluetooth & devices and pair it again to reset its profile.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If these steps do not restore audio, [ask for help](/#consult) with your Sound settings screenshot.
