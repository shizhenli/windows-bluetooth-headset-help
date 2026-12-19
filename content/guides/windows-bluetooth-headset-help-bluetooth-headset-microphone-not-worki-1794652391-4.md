---
title: "Bluetooth Headset Mic Not Detected on Windows 11: Repair Steps"
description: "Diagnose why Windows 11 shows 'Microphone Not Available' for a Bluetooth headset, then repair the Hands-Free profile, privacy settings, and drivers safely."
seo_title: "Bluetooth Headset Mic Not Detected on Windows 11: Repair Checklist"
seo_description: "Diagnose why Windows 11 shows 'Microphone Not Available' for a Bluetooth headset, then repair the Hands-Free profile, privacy settings, and drivers safely."
keywords:
  - "bluetooth headset microphone not working windows 11"
date: "2026-11-14T19:55:49+08:00"
publishDate: "2026-11-14T19:55:49+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

When a Bluetooth headset connects but Windows 11 reports "Microphone Not Available," the usual cause is that the headset is running on the A2DP (stereo output) profile only, so no capture endpoint is exposed to the system. The second most common cause is a privacy or device-level microphone block that hides the endpoint even when the profile is active. Work through the checks below in order; each one rules out a specific layer rather than guessing.

If you are troubleshooting **bluetooth headset microphone not working windows 11** for the first time, start with the triage table, then move to the diagnostic commands. The same steps apply to a headset that connects but never appears under Input devices.

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Headset appears under Output but not under Input | A2DP-only connection; Hands-Free profile not negotiated | Sound settings > Input, then Device Manager > Bluetooth |
| "Microphone Not Available" in the app, device listed in Settings | App-level microphone permission or Windows privacy toggle off | Settings > Privacy & security > Microphone |
| Mic works in one app, silent in another | Per-app permission or exclusive-mode capture | App permissions list; Sound Control Panel > Recording > Advanced |
| Device shows a warning triangle in Device Manager | Driver or Bluetooth stack fault | Device Manager > Bluetooth and Sound, video and game controllers |
| Mic drops when audio plays | Headset switches between A2DP and Hands-Free; bandwidth conflict | Playback device selection and headset firmware mode |
| Mic works after reconnect, fails after sleep | Power management suspending the radio or endpoint | Device Manager > Bluetooth adapter > Power Management |

## Diagnostic steps: confirm what Windows actually sees

Open Settings > System > Sound and expand Input. If the headset is absent, the problem is at the profile or driver layer, not the app. If it is present but the level meter stays flat, the problem is capture or permission.

Run these commands in an elevated Terminal (right-click Start > Terminal (Admin)). They list endpoints, confirm the Bluetooth radio state, and surface driver errors.

```powershell
# List all capture endpoints and their status
Get-PnpDevice -Class AudioEndpoint | Where-Object { $_.FriendlyName -match 'Headset|Hands-Free|Bluetooth' } |
  Select-Object FriendlyName, Status, InstanceId

# Check the Bluetooth radio and adapter state
Get-PnpDevice -Class Bluetooth | Select-Object FriendlyName, Status, Problem

# Confirm the audio service is running
Get-Service Audiosrv, AudioEndpointBuilder | Select-Object Name, Status

# Show recent audio and Bluetooth driver events (last 24 hours)
Get-WinEvent -LogName System -MaxEvents 200 |
  Where-Object { $_.ProviderName -match 'BTH|Audio|HDAudio' -and $_.TimeCreated -gt (Get-Date).AddHours(-24) } |
  Select-Object TimeCreated, ProviderName, Id, LevelDisplayName
```

If `Get-PnpDevice` returns no Hands-Free endpoint for the headset, Windows never negotiated the capture profile. Re-pair the device (remove it in Settings > Bluetooth & devices, then add it again) and watch whether a second entry appears with "Hands-Free AG Audio" in the name.

For a deeper look at the endpoint graph, open `mmsys.cpl` (Run > `mmsys.cpl`), go to the Recording tab, right-click in empty space, and enable "Show Disabled Devices" and "Show Disconnected Devices." A greyed Hands-Free entry means the profile exists but is not active; a missing entry means it was never created.

Event logs live under Event Viewer > Windows Logs > System and Applications and Services Logs > Microsoft > Windows > Bluetooth. Filter by the headset's MAC address if you need to isolate one device.

## Safe repair sequence

Apply these in order and retest after each. Stop when the input meter responds.

1. **Force the Hands-Free profile.** Settings > Bluetooth & devices > Devices > your headset > Additional device settings (or the classic Sound Control Panel). In `mmsys.cpl` > Playback, set "Headset (Hands-Free AG Audio)" as the default communication device; in Recording, set the matching Hands-Free microphone as default. This is the single most effective fix for the "not available" error.
2. **Check privacy toggles.** Settings > Privacy & security > Microphone: turn on "Microphone access," "Let apps access your microphone," and the specific app entry. Also confirm the global device-level toggle under "Let desktop apps access your microphone."
3. **Disable exclusive mode.** `mmsys.cpl` > Recording > your mic > Properties > Advanced: clear "Allow applications to take exclusive control of this device."
4. **Update or roll back the driver.** Device Manager > Sound, video and game controllers > your Bluetooth audio device > Update driver, or Properties > Driver > Roll Back if a recent update broke capture. For the radio, Device Manager > Bluetooth > adapter > Update driver.
5. **Disable power saving.** Device Manager > Bluetooth adapter > Properties > Power Management: clear "Allow the computer to turn off this device to save power." Repeat for the audio endpoint under Human Interface Devices if present.
6. **Re-pair cleanly.** Remove the headset, restart the PC, then pair again. Some headsets require holding the pairing button until the LED alternates before Windows will negotiate Hands-Free.

### Verification pass condition

The repair is complete when all of the following are true at once: the headset appears under Settings > System > Sound > Input with a live level meter when you speak; `Get-PnpDevice` lists a Hands-Free endpoint with Status `OK`; and the target app (Teams, Zoom, Voice Recorder) shows the headset in its own microphone selector and captures audio. If the meter moves in Settings but not in the app, the remaining fault is app-level permission, not the driver.

### Backup and rollback

Before changing drivers, create a restore point: Run > `SystemPropertiesProtection` > Create. Export the current driver package so you can reinstall it: Device Manager > device > Properties > Driver > Export, or use `pnputil /export-driver oemXX.inf C:\DriverBackup` from an elevated prompt. If capture breaks after a change, roll back via Device Manager > Driver > Roll Back, or reinstall the exported INF with `pnputil /add-driver C:\DriverBackup\oemXX.inf /install`. For Bluetooth pairing state, removing and re-adding the device is the rollback; there is no persistent pairing backup.

## When the headset stays on A2DP only

Some headsets expose Hands-Free only in a specific mode, and some adapters refuse to negotiate it while stereo playback is active. If the input endpoint appears only when no audio is playing, the headset is switching profiles on demand. Check the headset manual for a mode switch or a companion app setting. If the adapter is old or a USB dongle, test with a different adapter to confirm the radio is the limit. For related output-side symptoms, see [Windows Bluetooth Headset Connected but No Sound: Check Output and Mic](/guides/windows-bluetooth-headset-help/) and [Windows 11 Bluetooth Headset Connected but Silent: Verify Output Device and Mic](/guides/windows-bluetooth-headset-help-windows-bluetooth-headset-connected-bu-1794652383-2/). If audio also cuts in and out, the profile switching may be colliding with playback; see [Bluetooth Headphones Stuttering Windows 11: Fix Audio Cutting In and Out During Playback](/guides/windows-bluetooth-headset-help-bluetooth-headphones-stuttering-window-1794652402-7/).

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## FAQ

### Why does Windows 11 say "Microphone Not Available" when the headset is connected?

Because the connection is using the A2DP stereo profile, which carries output only. Windows exposes a microphone endpoint only after the Hands-Free (HFP) profile is negotiated. Setting the Hands-Free device as the default communication device, or re-pairing the headset, usually forces that negotiation.

### The mic is listed in Settings but apps cannot see it. What is blocking it?

App-level microphone permission. Check Settings > Privacy & security > Microphone for the specific app, and confirm the app's own audio settings point at the headset rather than the laptop array. Exclusive-mode capture can also lock the endpoint to one app.

### Do I need to reinstall the Bluetooth driver to fix this?

Rarely. Re-pairing and selecting the Hands-Free endpoint resolves most cases. Reinstall or roll back the driver only if Device Manager shows a warning, the endpoint never appears after a clean re-pair, or the fault started right after a driver update.

### Why does the microphone work, then stop after the PC sleeps?

Power management is suspending the Bluetooth radio or the audio endpoint. Clear "Allow the computer to turn off this device to save power" on the Bluetooth adapter and the audio device, then test a sleep and wake cycle.

## Escalation

If the endpoint still does not appear after a clean re-pair, a driver rollback, and a privacy reset, the fault is likely in the adapter firmware or a conflicting audio stack. For multi-adapter or managed environments, the [diagnostic kit](/diagnostic-kit/) collects the endpoint and event data needed to isolate it. If you want a second pass on a stubborn setup, you can [request a review](/#consult) with the command output attached.
