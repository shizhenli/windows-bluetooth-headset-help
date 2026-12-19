---
title: "Windows Bluetooth Headset No Sound: Fix Output and Mic Routing"
description: "Diagnose Windows Bluetooth headset no sound by checking output routing, Hands-Free vs Stereo endpoints, and mic privacy settings, with rollback steps."
seo_title: "Windows Bluetooth Headset No Sound: Output and Mic Routing Fix"
seo_description: "Diagnose Windows Bluetooth headset no sound by checking output routing, Hands-Free vs Stereo endpoints, and mic privacy settings, with rollback steps."
keywords:
  - "windows bluetooth headset no sound"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Audio Devices"
category_slug: "audio-devices"
---

A Bluetooth headset that shows "Connected" but plays nothing is usually routed to the wrong endpoint: Windows keeps the headset on the Hands-Free (telephony) profile, or the default output device is still the speakers. If you are chasing **windows bluetooth headset no sound**, confirm which endpoint is actually active and whether the headset is muted at the hardware level before touching drivers.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Headset shows Connected, but the volume mixer shows no activity | Default output is still speakers or a monitor | Settings > System > Sound > Output, pick the headset endpoint |
| Two entries appear: "Headset (Hands-Free AG Audio)" and "Headphones (Stereo)" | Wrong profile selected; telephony profile carries no media | Select the Stereo entry, then retest playback |
| Sound works in a call app but not in a browser or player | Per-app output device override | Settings > System > Sound > Volume mixer, check the app's output |
| Headset mic is silent while playback works | Microphone privacy toggle or wrong input device | Settings > Privacy & security > Microphone, and Sound > Input |
| Audio cuts out or stutters rather than going fully silent | 2.4 GHz interference or power management | Move the adapter, disable USB selective suspend |

## Confirm the active endpoint before changing anything

Open **Settings > System > Sound** and read the Output section. Windows 11 lists each Bluetooth endpoint separately. A headset in Hands-Free mode appears as "Headset (Hands-Free AG Audio)"; the media-capable endpoint appears as "Headphones (Stereo)" or "Headset (Stereo)". If the Stereo entry is missing entirely, the headset has not negotiated the A2DP profile and the pairing needs to be redone.

For a faster, scriptable view, list the render and capture endpoints from an elevated PowerShell session:

```powershell
Get-PnpDevice -Class AudioEndpoint |
  Select-Object Status, FriendlyName, InstanceId |
  Format-Table -AutoSize

# Show the current default playback device via the registry
Get-ItemProperty 'HKCU:\Software\Microsoft\Multimedia\Sound Mapper' |
  Select-Object Playback, Record
```

If the Stereo endpoint is absent, remove the device in **Settings > Bluetooth & devices**, put the headset into pairing mode, and pair again. Re-pairing forces a fresh profile negotiation.

## Reproduce the fault with a known-good source

Isolate whether the problem is the headset, the endpoint, or the application:

1. Play a local audio file in Windows Media Player or the Films & TV app. If that works but a browser does not, the fault is per-app routing, not the headset.
2. Open **Settings > System > Sound > Volume mixer** while audio plays. A moving level meter on the headset endpoint means Windows is sending audio; a flat meter means the app is outputting elsewhere.
3. Switch the headset off and on. If the endpoint disappears from the Output list and returns under a different name, the profile negotiation is unstable.
4. Test the microphone in **Settings > System > Sound > Input** and watch the input level bar while speaking. No movement means the mic path is blocked, not the playback path.

If playback is fine but the mic reports "Microphone not available," the problem is on the capture side; the [microphone-specific fix](/guides/windows-bluetooth-headset-help-bluetooth-headset-microphone-not-worki-1794652391-4/) covers that path in detail. If audio plays but drops in and out, treat it as an interference fault and follow the [stuttering playback guide](/guides/windows-bluetooth-headset-help-bluetooth-headphones-stuttering-window-1794652402-7/) instead.

## Safe repair sequence

Work through these in order and retest after each step. Stop as soon as sound returns.

1. **Set the default output explicitly.** Settings > System > Sound > Output, select the Stereo endpoint, then set it as default. Do the same for Input if you need the mic.
2. **Disable the Hands-Free endpoint if you do not use it for calls.** In **Control Panel > Hardware and Sound > Sound > Playback**, right-click "Headset (Hands-Free AG Audio)" and choose Disable. This prevents Windows from falling back to a profile that carries no media audio.
3. **Check per-app overrides.** Settings > System > Sound > Volume mixer > Reset, then set each app to "Default device."
4. **Allow microphone access.** Settings > Privacy & security > Microphone: enable microphone access and app access, then confirm the headset is the selected input.
5. **Disable power saving on the radio.** Device Manager > Bluetooth, right-click the adapter > Properties > Power Management, clear "Allow the computer to turn off this device to save power." Repeat for the headset entry under Bluetooth.
6. **Restart the audio stack** if endpoints are stale:

```powershell
Restart-Service Audiosrv -Force
Restart-Service AudioEndpointBuilder -Force
```

7. **Reinstall the audio driver as a last resort.** Device Manager > Sound, video and game controllers, right-click the Bluetooth audio device, Uninstall device, then scan for hardware changes.

### Verification pass condition

Play a local file and confirm all three: the Volume mixer meter moves on the Stereo endpoint, the Output list shows the Stereo endpoint as default, and the Input level bar moves when you speak into the mic. All three passing means routing and capture are correct. If only playback passes, return to the microphone steps.

### Backup and rollback

Before step 7, export the current driver state so you can restore it:

```powershell
pnputil /export-driver * C:\DriverBackup\Audio
```

To roll back, open Device Manager, right-click the device, choose Update driver > Browse my computer > Let me pick, and point to the exported folder. If you disabled the Hands-Free endpoint in step 2, re-enable it from the same Sound > Playback dialog. If the headset still will not negotiate the Stereo profile after a reinstall, remove the pairing entirely and pair it again from scratch.

![Windows sound settings showing a Bluetooth headset output and microphone](/images/service-detail-960.webp "Windows Bluetooth output and microphone check")

## FAQ

### Why does my Bluetooth headset show connected but play no sound in Windows 11?

Because "Connected" only means the Bluetooth link is up, not that Windows is sending audio to the media endpoint. Check Settings > System > Sound > Output and select the Stereo entry, then confirm the Volume mixer meter moves during playback.

### Why are there two entries for the same headset in the sound settings?

Bluetooth headsets expose two profiles: Hands-Free for calls and Stereo for media. Windows lists them as separate endpoints. Media apps must use the Stereo entry; the Hands-Free entry carries telephony audio only.

### How do I make the headset the default device again after an update?

Open Settings > System > Sound > Output, select the Stereo endpoint, and set it as default. If Windows keeps reverting, disable the Hands-Free endpoint in the classic Sound dialog so the fallback is removed.

### Does disabling the Hands-Free endpoint break my microphone?

It removes the telephony profile, so call apps that rely on it may lose mic access. If you need the mic, leave it enabled and instead set the Stereo endpoint as default for playback.

## When to escalate

If the Stereo endpoint never appears after re-pairing, or the fault returns after every reboot, the issue is likely adapter firmware or a conflicting driver stack. Run the checks in the [diagnostic kit](/diagnostic-kit/) to capture endpoint and driver state before changing anything else. For environments with managed devices or multiple headsets, [book a short consult](/#consult) rather than swapping hardware blindly. For a step-by-step walkthrough of the output-and-mic verification order, see [Windows 11 Bluetooth Headset Connected but Silent](/guides/windows-bluetooth-headset-help-windows-bluetooth-headset-connected-bu-1794652383-2/).
