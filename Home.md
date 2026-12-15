# BlueToolFixup: wideband HFP (mSBC and AAC-ELD)

Wideband call audio for USB Bluetooth controllers driven through BlueToolFixup on macOS 12 and
later. Without it every headset falls back to CVSD 8 kHz in calls, FaceTime, Siri and dictation,
because `bluetoothd` treats a non-Apple controller as `THIRD_PARTY_DONGLE` and offers no wideband
codec.

**Opt-in.** Nothing of this is active without one of the boot-args below: no `bluetoothd` patch
beyond upstream BlueToolFixup, no USB hook, no ioreg entry.

## Which boot-arg

| Controller | Boot-arg | You get |
|---|---|---|
| Broadcom with controller mSBC: DW1820A, DW1830 | `-btlfxuwbsautonative` | AAC-ELD 24 kHz for AirPods/Beats, mSBC 16 kHz for other headsets |
| Intel AX210 | `-btlfxuwbsauto` | AAC-ELD 24 kHz for AirPods/Beats, mSBC 16 kHz for other headsets |
| MediaTek MT7925 | `-btlfxwbs` **or** `-btlfxuwbs` (not auto, see limitations) | `-btlfxwbs`: mSBC 16 kHz for every headset, AirPods included. `-btlfxuwbs`: AAC-ELD 24 kHz for AirPods/Beats, CVSD for others |
| BCM20702 family, Intel AC9560 / 8265, other controllers | `-btlfxuwbs` | AAC-ELD 24 kHz for AirPods/Beats, CVSD for others |

AAC-ELD is Apple's codec: only AirPods and Beats use it. mSBC is the HFP 1.6 wideband codec of
most other headsets. A headset that supports neither stays on CVSD in every mode.

## Boot-args

| Boot-arg | What it does |
|---|---|
| `-btlfxuwbs` | **AAC-ELD.** Enables AAC-ELD in `bluetoothd` and moves transparent SCO to USB alt setting 1. The kernel part rebuilds the controller's 24-byte SCO packets into the 60-byte AAC-ELD packets `bluetoothd` expects. Works on any USB controller; the audio is encoded by macOS. |
| `-btlfxwbs` | **mSBC by the standard HCI command.** Enables mSBC in `bluetoothd`; the kernel sends `bluetoothd`'s Setup Synchronous Connection (`0x0428`) as Enhanced Setup (`0x043D`) with mSBC, and renames the answer back. The controller encodes mSBC. Works where the controller accepts it: MT7925, AX210. Turns itself off until reboot if the controller rejects the command. |
| `-btlfxwbsnative` | **mSBC by the Broadcom commands.** Enables mSBC in `bluetoothd` and lets it send the Broadcom vendor commands that switch the controller codec on. DW1820A, DW1830; not the BCM20702 family. |
| `-btlfxuwbsauto` | AAC-ELD + mSBC (`-btlfxwbs`) in one boot. The SCO alt setting follows the codec of each call (AAC-ELD → alt 1, mSBC → alt 4, CVSD → alt 2). |
| `-btlfxuwbsautonative` | AAC-ELD + mSBC (`-btlfxwbsnative`) in one boot, alt by codec. |
| `-btlfxnopace` | With a mode: turns off the SCO pacing (below). For comparison, or if the pacing is suspected. |
| `-btlfxcaps` | Diagnostics, read-only: publishes the controller's answers to `bluetoothd`'s own startup queries (version, supported commands, features) and the HFP counters in ioreg. Sends nothing to the controller. |

`-btlfxuwbs` together with `-btlfxwbs` (`-btlfxwbsnative`) is the same as `-btlfxuwbsauto`
(`-btlfxuwbsautonative`). `-btlfxwbsnative` wins over `-btlfxwbs`.

### SCO pacing

Every HFP mode also turns on three protections against `bluetoothd` stalls (`-btlfxnopace` turns
them off). When `bluetoothd` is late with a USB request, the bus drops its first frames and the
call audio can stay broken until the call ends.

* a request that would start too late is moved to the next free bus frame; one the bus rejects as
  too old is sent again (the audio runs a few ms later, nothing is dropped);
* outgoing call audio is sent from a kernel copy, back to back, so a short stall does not leave
  a hole on the bus;
* bytes that were lost anyway are replaced by whole HCI packets of silence, so the stream stays
  aligned.

The kext never changes audio samples; it only adds silence where bytes were already lost.

## Scope and safety

* Only `bluetoothd` and the Bluetooth controller are touched. Every USB hook checks that the
  transfer comes from `bluetoothd` and has the shape of Bluetooth HCI / SCO traffic; everything
  else (other USB devices, other processes, a dongle passed through to a VM) goes to the original
  function unread and unchanged.
* Each mode installs only the hooks it needs (`-btlfxwbsnative -btlfxnopace`: none).
* A `bluetoothd` patch that needs a kernel part is applied only once that part is in place;
  otherwise the headset stays on CVSD, as without the kext.
* Works next to IntelBluetoothFirmware and IntelBTPatcher.

## Checking

```
log show --last boot --predicate 'eventMessage CONTAINS "btlfx"' | grep hfp
```

Expected: `hfp: uwbs=… wbs=… native=… auto=… pace=…`, `routed …`, and after the first headset
connection `applied … patch to bluetoothd`. In a call, Audio MIDI Setup shows the headset input
at **24 000 Hz** (AAC-ELD), **16 000 Hz** (mSBC) or 8 000 Hz (CVSD).

With `-btlfxcaps` added:

```
ioreg -l -w0 | grep -o '"BlueToolFixupController" = {[^}]*}'
ioreg -l -w0 | grep -o '"BlueToolFixupHfpRx" = {[^}]*}'
```

## Tested

Headsets: AirPods 2 (A2031) for AAC-ELD; Redmi Buds 4 Pro and Sony WH-CH720N for mSBC.
"release" is the build this page describes (called min RC while it was tested); "dev" are the development builds before
it, with the same code paths plus test-only features.

| Controller | macOS | Mode | Result | Build |
|---|---|---|---|---|
| MediaTek MT7925 (BT firmware 20250526153203) | Sequoia 15.8.1 | `-btlfxuwbs` | AAC-ELD → CVSD → AAC-ELD in one boot: all clean both ways | min RC, 2026-12-10 |
| MediaTek MT7925 (20250526153203) | Tahoe 26.7.2 | `-btlfxuwbsauto` | AirPods AAC-ELD, two short calls (no mSBC call in that boot), clean both ways (patterns and the Sequoia-built WTLWirelessBt plugin work on Tahoe) | min RC, 2026-12-10 |
| MediaTek MT7925 (20250526153203) | Sequoia 15.8.1 | `-btlfxwbs` | mSBC on AirPods and Redmi, clean; moving a call between the two during the call is seamless | min RC, 2026-12-10 |
| MediaTek MT7925 (20250526153203) | Sequoia 15.8.1 | `-btlfxuwbsauto` | AAC-ELD clean, then mSBC clean, then AAC-ELD garbled both ways (controller, see limitations) | min RC, 2026-12-10 |
| MediaTek MT7925 (20260813113236) | Sequoia 15.8.1 | `-btlfxwbs` | mSBC clean both ways | dev, 2026-11-12 |
| Broadcom DW1820A (BCM4350C5, `0A5C:6412`) | Sequoia 15.8.1 | `-btlfxuwbsautonative` | AirPods AAC-ELD → Redmi mSBC → AirPods AAC-ELD in one boot, every call clean both ways (unlike MT7925, AAC-ELD after mSBC is fine) | min RC, 2026-12-10 |
| Broadcom DW1820A (BCM4350C5, `0A5C:6412`) | Sequoia 15.8.1 | `-btlfxuwbs` | AAC-ELD clean both ways | dev, 2026-11-07 |
| Broadcom DW1820A | Sequoia 15.8.1 | `-btlfxwbsnative` | mSBC clean both ways (AirPods 2, WH-CH720N) | dev, 2026-11-07 |
| Broadcom DW1820A | Sequoia 15.8.1 | `-btlfxuwbsautonative` | AirPods AAC-ELD and Redmi mSBC in one boot, clean | dev, 2026-11-17 |
| Broadcom DW1820A | Sequoia 15.8.1 | `-btlfxwbs` | does not work: the controller rejects `0x043D`; use `-btlfxwbsnative` | dev, 2026-11-17 |
| Broadcom DW1830 (`0A5C:6410`) | Sequoia 15.8.1 | `-btlfxuwbs`, `-btlfxwbsnative` | AAC-ELD and mSBC, both clean both ways | dev, 2026-11-08 |
| Intel AX210 (`8087:0032`) | Sequoia 15.8.1 | `-btlfxuwbs` | AAC-ELD clean both ways | dev, 2026-11-08 |
| Intel AX210 | Sequoia 15.8.1 | `-btlfxuwbsauto` | Redmi mSBC and AirPods AAC-ELD in one boot, clean both ways, FaceTime included | dev, 2026-11-25 |
| Intel AC9560 (`8087:0AAA`) | not recorded | `-btlfxuwbs` | AAC-ELD, 24 kHz mic | dev, 2026-11-09 |
| Intel AC9560 | not recorded | `-btlfxwbs` | does not work: silent both ways | dev, 2026-11-17 |
| BCM20702A0/A1 (`04CA:2003`, `0A5C:6417`, `04CA:200B`) | Sequoia 15.8.1 | `-btlfxuwbs` | AAC-ELD works; on the BCM94352Z module headset audio clean in about one start of five | dev, 2026-11-08 |
| BCM20702 family | Sequoia 15.8.1 | `-btlfxwbsnative` | does not work: the controller does not run the mSBC codec | dev, 2026-11-08 |
| Realtek RTL8822BE (`0BDA:B00B`) | Ventura 13.7.8 | `-btlfxuwbs` | patterns apply and AAC-ELD is negotiated, but this system had no Bluetooth audio at all, A2DP included (controller setup, not HFP) | dev, 2026-11-17 |

Not yet run on the release build: Intel AX210 and AC9560 (the "dev" results above used the same
code paths), BCM20702, DW1830, Realtek.

`bluetoothd` patterns are verified on Tahoe 26.7.2 (25G332), Sequoia 15.8.1 (24H32) and Ventura
13.7.8 (22H730; the Ventura set also matches Monterey). Other builds may need new patterns; the
log then shows no `applied … patch` line and the headset stays on CVSD.

## Known limitations

### Do not combine with another HFP patch

BTLEAdvFixup from ForbiddenItlwmEnhanced has its own HFP option (`-btleadvhfpcodec`). It patches
the same `bluetoothd` checks and hooks the same SCO stream, so with both enabled the incoming
AAC-ELD stream is rebuilt twice and the call breaks. Use one or the other. BTLEAdvFixup and
ForbiddenItlwm without `-btleadvhfpcodec` (AirDrop, Instant Hotspot) are not affected.

### Switching AirPods (AAC-ELD) ↔ another headset during a call restarts bluetoothd

AAC-ELD runs on USB alt setting 1, mSBC on alt 4, CVSD on alt 2. Moving a running call to a
headset with another codec changes the alt setting, and `bluetoothd` crashes on that (a bug in
its own SCO read path; it happens with the kernel hooks off too). It restarts and the headsets
reconnect after a few seconds. End the call, choose the other headset, call again. Moving a call
between two headsets with the same codec (for example two mSBC headsets) is seamless.

### MT7925: AAC-ELD needs an older controller firmware

From MT7925 Bluetooth firmware build **20250721233113** on (all later builds tested, up to
20261016233221), the controller writes the mSBC sequence number into byte 1 of every 60-byte
transparent SCO packet. For AAC-ELD that byte is the frame length, so the headset hears garbled
audio (the microphone stays clean; mSBC is not affected). Build **20250526153203** is the last
good one. The firmware is loaded by the MT7925 driver kext (for example WTLWireless), not by
BlueToolFixup; the chip keeps it while powered, so shut down fully after changing it.

| Firmware build | AAC-ELD headset audio |
|---|---|
| 20250305133215 | clean |
| 20250526153203 | clean (last good) |
| 20250721233113 | garbled (first bad) |
| 20251015213201, 20260813113236, 20261016233221 | garbled |

### MT7925: no AAC-ELD after an mSBC call (no auto mode)

After one mSBC call set up with `0x043D`, the MT7925 zero-fills parts of every later AAC-ELD link
(every second AAC-ELD frame is cut), so the next AirPods call is garbled both ways. Turning
Bluetooth off and on does not clear it (`bluetoothd` resets the controller); a cold start does.
A CVSD call does not cause it. Use `-btlfxwbs` or `-btlfxuwbs` on MT7925, not the auto mode.

### Controller mSBC is not available everywhere

macOS has no host mSBC encoder: mSBC needs a controller that encodes it. MT7925 and AX210 do it
with the standard command (`-btlfxwbs`), DW1820A and DW1830 with the Broadcom commands
(`-btlfxwbsnative`). The BCM20702 family, Intel AC9560 and the tested Realtek do not; there only
AAC-ELD (AirPods/Beats) is wideband.

### Other

* **Clicks at call start:** sometimes a short click when a call starts. In the captures it is a
  ~20 ms gap of silence in `bluetoothd`'s own outgoing stream (seen with CVSD and mSBC, AirPods
  included); the kext does not create or change it.
* **Silence after switching the output during playback:** an app keeps sending to the previous
  output until playback is paused and resumed (CoreAudio).
* **Two headsets connected:** one sometimes drops, or does not get A2DP back after a call
  (`bluetoothd`, also without these flags).
* **Stuck Bluetooth after several `bluetoothd` crashes** (headsets drop after a few seconds,
  `OI_HCIIfc_FatalErrorDetected` in the log): the module keeps power over a restart. Shut down,
  unplug the charger for 15-20 s, start again.
* Do not set NVRAM `bluetoothHostControllerSwitchBehavior=never` with a USB controller: it
  switches `bluetoothd` to the internal Apple controller path.

## Reporting a problem

Boot-args, controller (`ioreg -l -w0 | grep -o '"BlueToolFixupController" = {[^}]*}'` with
`-btlfxcaps`), macOS build, headset, and right after the failing call:

```
log show --last 15m --predicate 'eventMessage CONTAINS "btlfx" OR process == "bluetoothd"' > btlfx.txt
ioreg -l -w0 | grep -o '"BlueToolFixupHfpRx" = {[^}]*}' > hfprx.txt
```

If `bluetoothd` restarted: the newest `bluetoothd-*.ips` from `/Library/Logs/DiagnosticReports/`.
