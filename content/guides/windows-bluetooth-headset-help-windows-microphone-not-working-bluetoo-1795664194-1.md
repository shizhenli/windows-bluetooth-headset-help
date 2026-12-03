---
title: "Windows Microphone Not Working Bluetooth: Fix 'Microphone Not Available' When Apps Can't Select It"
description: "Fix the 'microphone not available' error on Windows 11 when your Bluetooth headset's mic can't be selected in apps, even though audio output works."
seo_title: "Windows Microphone Not Working Bluetooth: Fix 'Microphone Not Available' When Apps Can't Select It"
seo_description: "Fix the 'microphone not available' error on Windows 11 when your Bluetooth headset's mic can't be selected in apps, even though audio output works."
keywords:
  - "windows microphone not working bluetooth"
date: 2026-11-29T11:10:59+08:00
lastmod: 2026-11-29T21:24:12+08:00
publishDate: 2026-11-29T11:10:59+08:00
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

You're on a Windows 11 PC with a Bluetooth headset, audio output works fine, but apps can't select the headset microphone and you're stuck at the microphone is not available step. Let's run a controlled diagnosis to restore the expected outcome: microphone is not available.

## Check Windows microphone privacy and app permissions

Open Settings > Privacy & security > Microphone. Ensure Microphone access is on and Let apps access your microphone is on. Under Let desktop apps access your microphone, verify the toggle is on. If your app is listed, make sure its individual switch is enabled. Result interpretation: if Microphone access is off, apps cannot see any input device; turn it on and retest.

## Confirm the headset's microphone is enabled in Sound settings

Right-click the speaker icon in the taskbar and choose Sound settings. Under Input, select your Bluetooth headset. If it is not listed, click Manage sound devices and check whether the headset microphone is disabled; enable it. Then open Device properties and set it as the default input. Result interpretation: if the headset appears only under Output, do not assume the Hands-Free profile is missing; the version, driver, or exposed input endpoint may differ. Check the Input device list, the app's own audio settings, and Windows microphone permissions before re-pairing.

## Re-pair the headset to refresh both profiles

Go to Settings > Bluetooth & devices. Remove the headset, then pair it again. The pairing UI and available profiles vary by Windows version and headset; do not assume both Headset and Hands-Free options are always shown. After reconnecting, return to Sound settings and confirm the microphone appears under Input. This is a common fix for **windows microphone not working bluetooth** issues where the mic profile fails to load.

## Verification test

Open Settings > System > Sound > Input and speak; the input level bar should move. Then test in your app. If the bar moves but the app still can't select the mic, the app's own audio settings are the blocker.

## Rollback note

If re-pairing causes new issues, remove the device and pair again, or use System Restore to revert recent changes. For guided help, include the Windows version, headset model, whether the mic appears under Input, the app's audio settings, and the exact permission state in your request. [Ask for help](/#consult).
