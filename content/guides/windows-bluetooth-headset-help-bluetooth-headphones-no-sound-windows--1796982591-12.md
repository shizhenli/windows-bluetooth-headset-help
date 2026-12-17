---
title: "Bluetooth Headphones No Sound Windows 11: Fix the Silent Connected Headset"
description: "Windows 11 shows your Bluetooth headset connected but silent. Follow these focused checks to restore sound without reinstalling drivers or resetting your PC."
seo_title: "Bluetooth Headphones No Sound Windows 11: Silent Connected Headset Fix"
seo_description: "Windows 11 shows your Bluetooth headset connected but silent. Follow these focused checks to restore sound without reinstalling drivers or resetting your PC."
keywords:
  - "bluetooth headphones no sound windows 11"
date: 2026-12-17T11:13:14+08:00
publishDate: 2026-12-17T11:13:14+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Bluetooth headset shows as connected in Windows 11, but the earphones stay silent and you need working audio now.

## Confirm the active output device

Open Settings > System > Sound. Under Output, select your Bluetooth headset explicitly. If Windows lists it as unavailable or shows a different device as default, click the headset and set it as default. Then play a short system sound. If you hear it, the issue was device selection; if not, continue.

## Check the headset's two audio profiles

In the same Sound settings, open All sound devices and find your headset. You may see two entries: Stereo (music) and Hands-Free (calls). Select Stereo and set it as default. Test again. If Stereo works but Hands-Free is silent, the headset is stuck in call mode; disconnect and reconnect it, then retest.

## Run the audio troubleshooter

Go to Settings > System > Sound > Troubleshoot common sound problems. Choose your headset when prompted. Read the result: if it reports "Audio services not responding," restart the Windows Audio service via Services (services.msc). If it finds no fault, move on.

## Verification test

Play a local audio file and watch the volume mixer. If the meter moves but you hear nothing, the fault is output routing or the headset itself. If the meter stays flat, the app is muted or using another device. This is the controlled diagnosis step for **bluetooth headphones no sound windows 11**.

## Rollback and recovery

Before changing Bluetooth drivers, create a restore point. If a driver update caused the silence, roll it back in Device Manager > Bluetooth adapter > Properties > Driver > Roll Back Driver. If rollback is unavailable, reinstall the adapter driver from your PC maker's support page.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If these checks leave the headset silent, [Ask for help](/#consult) with your Sound settings screenshot and troubleshooter result.
