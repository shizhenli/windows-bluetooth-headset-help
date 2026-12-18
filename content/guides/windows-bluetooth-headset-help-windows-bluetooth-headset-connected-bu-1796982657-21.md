---
title: "Windows 11 Bluetooth Headset Connected but No Audio: Quick Fix for Silent Output"
description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output without reinstalling drivers."
seo_title: "Windows Bluetooth Headset Connected but No Audio: Fix Silent Output"
seo_description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output without reinstalling drivers."
keywords:
  - "windows bluetooth headset connected but no audio"
date: 2026-12-18T11:13:16+08:00
publishDate: 2026-12-18T11:13:16+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You've paired your Bluetooth headset with your Windows 11 PC, and Windows confirms it's connected, but the output device stays silent—no system sounds, no music, nothing. Let's walk through a controlled diagnosis to get sound back.

## Check the active output device

Open Settings > System > Sound. Under Output, confirm your Bluetooth headset is selected. If it isn't, click it and test again. If it is selected but still silent, click the device and check its volume level—make sure it's not muted or set to 0. Also, open the classic Volume Mixer (right-click the speaker icon in the taskbar) and verify the headset isn't muted there.

## Verify the correct Bluetooth profile

Windows often exposes two entries for the same headset: "Stereo" (high-quality audio) and "Hands-Free" (for calls). In Sound settings, if you see both, select the Stereo profile. The Hands-Free profile can sometimes produce silence for media playback. If only Hands-Free appears, your headset may be in call mode—check its manual for how to switch to media mode.

## Run the audio troubleshooter

Go to Settings > System > Sound > Troubleshoot common sound problems. Let it detect and fix issues. If it reports that the audio device is disabled, enable it. If it finds no problem, continue.

## Restart the Bluetooth service

Press Win+R, type services.msc, and press Enter. Find Bluetooth Support Service, right-click it, and choose Restart. Then disconnect and reconnect your headset from Settings > Bluetooth & devices.

## Verification test

Play a short system sound (Settings > System > Sound > More sound settings > Sounds tab) or a local audio file. You should hear it through the headset. If not, try the headset with another device to rule out hardware failure.

## Rollback note

If you changed any settings, note them so you can revert. For driver changes, use Device Manager > Bluetooth > your adapter > Properties > Driver > Roll Back Driver.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

Still stuck? [Ask for help](/#consult) and we'll diagnose your specific **windows bluetooth headset connected but no audio** case.
