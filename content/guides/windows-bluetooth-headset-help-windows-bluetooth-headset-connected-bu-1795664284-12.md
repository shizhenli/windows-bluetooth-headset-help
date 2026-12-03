---
title: "Windows 11 Bluetooth Headset Connected but Silent: Resolve the No-Audio State"
description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output and verify the fix."
seo_title: "Windows 11 Bluetooth Headset Connected but Silent: Resolve the No-Audio State"
seo_description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused steps to restore audio output and verify the fix."
keywords:
  - "windows bluetooth headset connected but no audio"
date: 2026-12-03T11:13:19+08:00
publishDate: 2026-12-03T11:13:19+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Windows 11 PC lists the Bluetooth headset as connected, yet the earpieces stay silent during calls or playback.

## Confirm the active output device
Open Settings > System > Sound. Under Output, select your Bluetooth headset explicitly. If Windows shows two entries for the same headset (often "Headphones" and "Headset"), choose the stereo entry for media. Result: if the volume meter moves but you hear nothing, the device selection is correct and the fault lies deeper; if the meter stays flat, Windows is still routing audio elsewhere.

## Check the Bluetooth profile and services
Go to Settings > Bluetooth & devices > Devices, click your headset, and open More Bluetooth options. In the Services tab, confirm "Audio Sink" and "Handsfree Telephony" are ticked. Untick and re-tick them, then click Apply. Result: Windows reinitializes the audio endpoints, which often clears a stalled profile.

## Restart the Bluetooth audio stack
Open Device Manager, expand Bluetooth, right-click your headset's adapter, and choose Uninstall device. Restart the PC; Windows reinstalls the driver automatically. Result: after reboot, reconnect the headset and test sound before changing any other setting.

## Verification test
Play a short local audio file and watch the Sound settings meter. Then join a test call and speak; the microphone level should respond. If both meters move and you hear audio, the **windows bluetooth headset connected but no audio** state is resolved.

## Rollback note
If uninstalling the adapter removed other Bluetooth devices, open Device Manager > Action > Scan for hardware changes, then re-pair them. System Restore can also revert driver changes.

If the meters still stay flat, [ask for help](/#consult) with your Sound settings screenshot.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")
