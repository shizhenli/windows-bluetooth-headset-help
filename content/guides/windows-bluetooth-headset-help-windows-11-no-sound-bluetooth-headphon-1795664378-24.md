---
title: "Windows 11 Bluetooth Headphones: Why They Connect but Stay Silent"
description: "Your Bluetooth headphones connect to Windows 11 but produce no sound? Follow these focused checks to diagnose and restore audio output."
seo_title: "Windows 11 No Sound Bluetooth Headphones: Fix Connected but Silent"
seo_description: "Your Bluetooth headphones connect to Windows 11 but produce no sound? Follow these focused checks to diagnose and restore audio output."
keywords:
  - "windows 11 no sound bluetooth headphones"
date: 2026-12-07T11:13:08+08:00
publishDate: 2026-12-07T11:13:08+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You've paired your Bluetooth headset, Windows 11 shows it as connected, but the output device stays silent—let's walk through a controlled diagnosis to fix this.

## Check the Active Output Device

Right-click the speaker icon in the system tray and select Sound settings. Under Output, confirm your Bluetooth headset is selected. If it's not listed, click Add device and re-pair. If it is listed but marked as "Not plugged in" or "Disabled," right-click it in the classic Sound panel (mmsys.cpl) and choose Enable. Result interpretation: if the device appears with a green check but still no sound, proceed to the next step.

## Verify the Bluetooth Profile in Use

Windows may connect your headset using the Hands-Free profile (for calls) instead of the Stereo profile (for media). In Sound settings, click your headset and check the dropdown for "Stereo" versus "Hands-Free AG Audio." Select Stereo. If only Hands-Free is available, open Device Manager, find your headset under Bluetooth, right-click, and select Uninstall device. Then re-pair the headset. This often resolves the **windows 11 no sound bluetooth headphones** issue when the wrong profile is stuck.

## Run a Verification Test

Play a short local audio file (not a browser tab) and watch the volume mixer. If the meter moves but you hear nothing, the headset may be muted or at zero volume—check its physical controls. If the meter doesn't move, the output is still misrouted; repeat the device selection step.

## Rollback and Recovery

If changes make things worse, use System Restore to revert to a point before you adjusted settings. Alternatively, remove the headset from Settings > Bluetooth & devices, restart your PC, and pair again.

Still stuck?

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

[Ask for help](/#consult) for a guided diagnostic.
