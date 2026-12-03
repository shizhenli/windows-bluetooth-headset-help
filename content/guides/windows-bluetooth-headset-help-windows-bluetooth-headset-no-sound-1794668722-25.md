---
title: "Why Your Bluetooth Headset Connects but Stays Silent on Windows 11"
description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
seo_title: "Why Your Bluetooth Headset Connects but Stays Silent on Windows 11"
seo_description: "Windows 11 shows your Bluetooth headset connected but no sound plays. Follow these focused checks to restore audio output without reinstalling drivers."
keywords:
  - "windows bluetooth headset no sound"
date: 2026-11-29T09:10:54+08:00
publishDate: 2026-11-29T09:10:54+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

Your Windows 11 PC says the Bluetooth headset is connected, but you hear nothing from it. Let's walk through a controlled diagnosis to fix this **windows bluetooth headset no sound** issue.

## Check the Active Output Device

Open Settings > System > Sound. Under Output, confirm your Bluetooth headset is selected. If it shows as an option but isn't active, click it. If the volume slider is muted or at zero, raise it. Result: the headset should become the default output and the meter should move when audio plays. If the meter moves but you hear nothing, continue below.

## Disable the Hands-Free Telephony Profile

Windows often routes audio to the headset's hands-free profile, which can be silent for media. In Settings > Bluetooth & devices > Devices, click your headset, then More Bluetooth options. In the Services tab, uncheck Hands-free Telephony and click Apply. Result: Windows should now use the stereo profile. Reconnect the headset and test again.

## Restart the Bluetooth Audio Services

Press Win+R, type services.msc, and press Enter. Find Bluetooth Audio Gateway Service and Bluetooth Support Service. Right-click each and choose Restart. Result: the services should return to Running. This clears temporary routing glitches without changing your settings.

## Verification Test

Play a short local audio file. Watch the volume meter in Settings > System > Sound. If the meter moves and you hear sound, the fix worked. If the meter moves but the headset stays silent, the headset may be paired to another device or in a low-power state. Power-cycle the headset and reconnect.

## Rollback Note

If disabling Hands-free Telephony breaks your microphone, re-enable it in the same Services tab and use a separate microphone for calls. For personalized help, [ask for help](/#consult).

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")
