---
title: "Windows 11 Bluetooth Headphones No Sound: Resolve the Silent Output"
description: "Windows 11 shows your Bluetooth headphones connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
seo_title: "Windows 11 Bluetooth Headphones No Sound: Fix Silent Output"
seo_description: "Windows 11 shows your Bluetooth headphones connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
keywords:
  - "windows 11 bluetooth headphones no sound"
date: 2026-12-01T11:13:13+08:00
publishDate: 2026-12-01T11:13:13+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You've paired your Bluetooth headset, Windows 11 says it's connected, but the output device stays silent—so you're stuck before any controlled diagnosis.

## Confirm the active output device
Open Settings > System > Sound. Under Output, select your Bluetooth headset. If it isn't listed, click Add device and pair it again. If it is listed but grayed out, right-click it and choose Set as default. Result to expect: the headset appears as the default output with a level meter. If the meter moves during playback but you hear nothing, the issue is likely volume or the headset itself.

## Check the headset's own controls
Many headsets have a physical mute switch or a volume dial at minimum. Set the dial to mid-range and toggle mute off. On the PC, open the volume flyout and confirm the output isn't muted and the slider is above zero.

## Run the audio troubleshooter
Go to Settings > System > Sound > Troubleshoot common sound problems. Choose your headset when prompted. If it reports that the device is disabled, enable it; if it finds no fault, move to the next check.

## Verify with a test tone
Play a short system sound from Settings > System > Sound > More sound settings > Playback tab, select the headset, and click Test. You should hear the tone in both ears. If the test is silent while the meter moves, the headset may be connected in hands-free mode—switch the output to the stereo entry for that headset.

## Rollback if a recent change caused this
If the silence began after a driver or Windows update, open Device Manager > Bluetooth, right-click the headset's adapter, and choose Properties > Driver > Roll Back Driver. If rollback is unavailable, uninstall the device and restart so Windows reinstalls it. Re-pair the headset afterward.

If these steps don't restore sound, the **windows 11 bluetooth headphones no sound** issue may need a closer look at your specific adapter and headset combination.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult).
