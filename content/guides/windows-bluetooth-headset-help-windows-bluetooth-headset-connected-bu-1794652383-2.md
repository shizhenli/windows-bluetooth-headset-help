---
title: "Bluetooth Headset Connected to Windows 11 but Silent: Output and Mic Checks"
description: "Diagnose a Windows 11 Bluetooth headset that shows connected but plays no audio. Verify the output device, test the mic, and roll back safely."
seo_title: "Windows Bluetooth Headset Connected but No Sound: Output and Mic Fix"
seo_description: "Diagnose a Windows 11 Bluetooth headset that shows connected but plays no audio. Verify the output device, test the mic, and roll back safely."
keywords:
  - "Windows Bluetooth Headset Connected but No Sound: Check Output and Mic"
date: "2026-11-14T19:55:49+08:00"
publishDate: "2026-11-14T19:55:49+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

A Bluetooth headset can show "Connected" in Windows 11 and still produce nothing, because the connection state and the audio endpoint are two separate things. The most common root cause is that Windows is still routing playback to the internal speakers or to a different Bluetooth profile (Hands-Free AG Audio instead of Stereo), so the headset is paired but never selected as the active output. This guide walks through **Windows Bluetooth Headset Connected but No Sound: Check Output and Mic** in the order that resolves the problem fastest, with verification and rollback steps.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Headset shows Connected, but sound comes from laptop speakers | Wrong default output endpoint | Settings > System > Sound > Output, pick the headset Stereo entry |
| Headset appears twice (Stereo and Hands-Free AG Audio) | Two Bluetooth profiles exposed as separate endpoints | Confirm which endpoint is default and which app is using the other |
| Sound plays but is muffled, mono, or low quality | Hands-Free profile active for playback | Switch output to the Stereo endpoint, not AG Audio |
| Playback works, microphone captures nothing | Mic endpoint disabled or app permission blocked | Settings > Privacy & security > Microphone, plus Sound > Input |
| Headset disconnects the moment audio starts | Power management or driver reset | Device Manager > Bluetooth adapter > Power Management |
| No headset entry in the output list at all | Pairing exists but audio service did not enumerate | Restart the Bluetooth Support Service, then re-check |

## Step 1: Confirm the active output endpoint

Open Settings > System > Sound. Under Output, expand the list and look for your headset. A Bluetooth headset usually exposes two entries: one labeled Stereo (the A2DP profile, used for music and general playback) and one labeled Hands-Free AG Audio (the HFP profile, used for calls). Select the Stereo entry and set it as default.

If the headset is missing from the list entirely, the audio service has not enumerated it. Open services.msc, find Bluetooth Support Service, and confirm it is Running with Startup type set to Automatic. Restart it if needed, then return to Sound settings.

For per-app routing, open Settings > System > Sound > Volume mixer. Windows 11 lets each application target a different output device, so a browser may still be sending audio to speakers while the system default is the headset. Set the app's output to the headset explicitly.

## Step 2: Verify the microphone endpoint and permissions

Under Settings > System > Sound > Input, select the headset microphone and watch the input level meter while you speak. A flat meter means the endpoint is selected but not receiving audio; a moving meter means the hardware path is fine and the problem is app-side.

Then check Settings > Privacy & security > Microphone. Confirm that Microphone access is on and that the specific application has permission. Desktop apps that bypass the modern permission model still depend on the endpoint being enabled in the classic sound panel.

For the classic view, run the following from a terminal to open the legacy recording devices dialog, which exposes disabled endpoints that Settings hides:

```powershell
# Open the classic Sound control panel on the Recording tab
mmsys.cpl ,,1
```

Right-click in the device list and enable Show Disabled Devices and Show Disconnected Devices. If the headset microphone appears greyed out, right-click it and choose Enable. Do the same on the Playback tab with `mmsys.cpl ,,0` if the Stereo endpoint is hidden.

## Step 3: Reproduce the fault with a known-good test

Before changing anything else, establish a repeatable test so you can tell whether a fix worked. Play a local audio file and speak into the headset at the same time, then check both meters.

```powershell
# List active audio endpoints and their current state
Get-PnpDevice -Class AudioEndpoint |
  Select-Object FriendlyName, Status, InstanceId |
  Format-Table -AutoSize

# Restart the Bluetooth audio-related services
Restart-Service -Name BthAvctpSvc -ErrorAction SilentlyContinue
Restart-Service -Name BTAGService -ErrorAction SilentlyContinue
Restart-Service -Name bthserv -ErrorAction SilentlyContinue
```

If the endpoint list shows the headset as Error or Unknown, the driver instance is unhealthy and a re-pair is usually required. If it shows OK but audio is still silent, the fault is routing or profile selection, not the driver.

For deeper logs, open Event Viewer and review Applications and Services Logs > Microsoft > Windows > Bluetooth, plus System > Microsoft > Windows > AudioEndpointBuilder. Look for repeated endpoint creation and removal events, which indicate the headset is cycling between profiles.

## Step 4: Apply safe repairs in order

Work through these in sequence and re-test after each one, so you know which change actually fixed the fault.

1. Set the Stereo endpoint as default output and default communication device.
2. Disable audio enhancements: Settings > System > Sound > your headset > Audio enhancements > Off.
3. In Device Manager, expand Bluetooth and Sound, video and game controllers. Right-click the headset entries and choose Update driver > Search automatically. If that fails, choose Uninstall device, then reconnect the headset to reinstall.
4. Open Device Manager > Bluetooth adapter > Properties > Power Management and clear "Allow the computer to turn off this device to save power."
5. If the headset still misbehaves, remove it in Settings > Bluetooth & devices, then pair it again. Re-pairing rebuilds both the A2DP and HFP endpoints.

If the microphone specifically reports "Microphone not available," the dedicated guide on [fixing the Bluetooth headset microphone error on Windows 11](/guides/windows-bluetooth-headset-help-bluetooth-headset-microphone-not-worki-1794652391-4/) covers the permission and driver path in more depth. If audio plays but cuts in and out, see [Bluetooth headphones stuttering on Windows 11](/guides/windows-bluetooth-headset-help-bluetooth-headphones-stuttering-window-1794652402-7/) instead, since that is a different fault class.

## Verification pass condition

A repair is confirmed only when all three of these hold at the same time:

- A local audio file plays audibly through the headset Stereo endpoint with the internal speakers muted.
- The input level meter in Settings > System > Sound > Input moves while you speak into the headset microphone.
- The endpoint list shows the headset as OK and it does not disappear when playback starts.

If any one of these fails, the fix is incomplete. Return to the triage table and re-check the corresponding row rather than repeating the whole sequence.

## Backup and rollback

Before uninstalling drivers or re-pairing, create a restore point so you can return to a known-good state:

```powershell
# Create a system restore point before driver changes
Checkpoint-Computer -Description "Before Bluetooth audio repair" -RestorePointType MODIFY_SETTINGS
```

To roll back, open System Properties > System Protection > System Restore and select the checkpoint you created. If you only changed settings, reverse them manually: re-enable audio enhancements, restore the previous default output device, and re-enable the power management checkbox. Re-pairing is reversible by removing the headset and pairing it again; no data is lost.

## FAQ

### Why does my Bluetooth headset show connected but play no sound in Windows 11?

Because "Connected" only means the Bluetooth link is up. Windows still needs a valid audio endpoint selected as the default output. In most cases the headset is paired but the Stereo endpoint is not the active default, or the Hands-Free AG Audio profile is selected instead.

### Should I choose Stereo or Hands-Free AG Audio for playback?

Choose Stereo for music, video, and general playback. Hands-Free AG Audio is the call profile; it uses a lower-quality codec and is intended for two-way voice. Selecting it for playback is a common cause of muffled or mono sound.

### My headset microphone is not detected even though playback works. What now?

Check Settings > Privacy & security > Microphone first, then open the classic Recording tab with `mmsys.cpl ,,1` and enable any greyed-out headset microphone. If it still does not appear, remove and re-pair the headset so the HFP endpoint is rebuilt.

### Can a Windows update break Bluetooth audio routing?

Yes. Driver and endpoint changes after an update can reset default devices or disable the audio service. Restarting the Bluetooth Support Service and re-selecting the Stereo endpoint resolves most post-update cases; a system restore point handles the rest.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

If the fault persists across re-pairing, driver reinstall, and a clean restore point, the issue is likely environmental: multiple Bluetooth adapters, a dock, or managed policy. The [diagnostic kit](/diagnostic-kit/) covers those multi-device setups, and you can [book a consultation](/#consult) if you want a second set of eyes on the logs. For the broader checklist, see the main guide on [Windows Bluetooth headset connected but no sound](/guides/windows-bluetooth-headset-help/).
