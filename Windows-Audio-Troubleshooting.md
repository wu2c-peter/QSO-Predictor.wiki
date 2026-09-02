# Windows Audio Troubleshooting

**Why TX audio dies silently on Windows — and how Audio Doctor finds the culprit in seconds**

*Content current as of v2.8.1 (September 2026). Audio Doctor is Windows-only — the Diagnostics-menu item does not appear on macOS/Linux. For per-release changes, see [GitHub releases](https://github.com/wu2c-peter/qso-predictor/releases).*

---

## The Short Version

If WSJT-X or JTDX decodes fine but your transmissions go nowhere — no modulation on the rig, nobody spotting you, RX perfect but TX dead — the problem is very often not in WSJT-X, not in the rig, and not in the cable. It's in a layer of Windows audio plumbing that is **invisible from inside WSJT-X** and **survives reboots**.

QSO Predictor's **Diagnostics → "Audio Doctor..."** diagnoses that layer. It is strictly read-only — in the dialog's own words: "Read-only diagnosis of the Windows audio path between WSJT-X/JTDX and your rig. Nothing is changed — each finding tells you where to fix it." Most findings include a clickable "Open ..." link that jumps straight to the exact Windows settings page where the fix lives.

## The Story That Started This

July 2026. After a browser session using [FT8web](https://ft8web.ok1cdj.com/) on the same rig codec, WSJT-X's TX audio went completely silent:

* RX worked perfectly — decodes flowing as usual
* A full cold boot (shutdown and power-on) didn't fix it
* Re-selecting the audio device inside WSJT-X didn't fix it
* Nothing inside WSJT-X looked wrong at all

The investigation that followed turned up a whole *family* of Windows failure modes that produce exactly this symptom — and explained why the cold boot proved nothing (see Fast Startup, below). Audio Doctor automates that investigation: what took hours of registry spelunking and forum archaeology now takes seconds.

## Why Windows Can Mute You Without Telling You

Windows treats your rig's sound codec as just another sound card — one that exists to play audio for human ears. Several "helpful" features follow from that assumption:

* Windows remembers a **volume and mute state for every app, on every device, in the registry** — it survives reboots and shows up nowhere inside the app.
* When something that looks like a **phone call** starts (a browser using a microphone counts), Windows turns other apps down so you can hear the call.
* **System sounds and default-device logic** happily route Windows dings to whatever device holds the default role — including your transmitter.
* **"Shut down" is not a reboot** on modern Windows, so the classic fix-everything power cycle doesn't do what you think it does.

None of this is a bug from Windows' point of view. All of it can kill your TX audio while leaving RX untouched and WSJT-X looking perfectly healthy.

## The Five Ways Windows Silently Kills TX Audio

### 1. The persisted per-app mute

**What happens:** Windows stores a per-app volume/mute for WSJT-X *on each specific device* in the registry. If WSJT-X ever gets muted (or its slider dragged to zero) on the rig codec — by a stray click in the Volume mixer, or by ducking (below) — that state is written to the registry and **survives reboots**.

**Why you can't see it:** It appears nowhere inside WSJT-X. It only silences playback (TX); recording (RX) is untouched. This is the classic "RX works, TX dead" failure.

**How Audio Doctor catches it:** the "Persisted Windows mixer state for WSJT-X/JTDX" check reads the registry-stored state directly — even when WSJT-X isn't running — and the "Live WSJT-X/JTDX audio session" check reads the live session while it is. Either flags a mute or near-zero volume as ✗ Problem.

### 2. Communications ducking

**What happens:** when any app opens a "communications" stream — and a browser using the mic counts — Windows lowers every other app's mixer slider. The Windows default is to reduce other sounds by 80% (Audio Doctor reports it as "Reduce other sounds by 80% (Windows default)"). Sometimes the lowered slider **sticks** after the "call" ends, and because per-app state persists (see #1), it can stick across reboots.

**Why you can't see it:** the ducking happens at the Windows mixer layer. WSJT-X's own Pwr slider and settings look normal.

**How Audio Doctor catches it:** the "Communications ducking" check reads the Communications-tab preference and flags anything other than 'Do nothing' as ⚠ Warning, with a link straight to the Communications tab.

### 3. Default-role reassignment

**What happens:** the rig codec ends up holding a Windows default role — either the **default playback device** (system sounds and general app audio go out over the air) or the **default communication device** (browser/VoIP audio counts as a call on the codec: calls could be transmitted, and a browser opening the codec's mic arms communications ducking against your TX audio). Windows sometimes reassigns these roles on its own when devices come and go.

**Why you can't see it:** everything keeps "working" — until a Windows ding goes out on 40m, or a browser tab silently ducks WSJT-X.

**How Audio Doctor catches it:** the "Windows default playback device" and "Windows default communication device" checks verify the codec holds **neither** role, and the "System sounds" check warns when system sounds are enabled while the codec is the default device.

### 4. Stale re-enumerated codec entries

**What happens:** most rig codecs (SignaLink, Digirig, IC-7300 and friends) report **no USB serial number**. Plug the same interface into a different USB port and Windows treats it as a brand-new device — you get "2- USB Audio CODEC" alongside the old entry. WSJT-X's stored device binding may still point at the old, now-dead entry.

**Why you can't see it:** WSJT-X's audio settings still show a device with the right-looking name. The dropdown doesn't tell you it's bound to a ghost.

**How Audio Doctor catches it:** the "Duplicate / stale codec entries" check flags leftover non-active codec entries lingering alongside the live one, and notes when the codec has been re-enumerated (renamed) so you know stored app bindings may be stale. The "Rig codec playback device" check confirms a matching device is present and active in the first place.

### 5. Fast Startup masking your "reboot"

**What happens:** with Fast Startup enabled (the Windows default), **"Shut down" does not reinitialize audio drivers** — it saves a kernel image and resumes it at power-on. Only "Restart" is a true reboot.

**Why it bites:** you power-cycle the PC to rule out driver weirdness, the problem persists, and you conclude the problem must be hardware. You've ruled out nothing — the audio stack never actually restarted.

**How Audio Doctor catches it:** the "Windows Fast Startup" check reads the flag and reminds you: when troubleshooting audio, use **Restart**, not Shut down.

## What Audio Doctor Actually Does

Open **Diagnostics → "Audio Doctor..."**. The dialog has two panels.

### Panel 1: Configuration audit

Eleven read-only checks, listed worst-first, each with a severity chip:

| Chip | Meaning |
| --- | --- |
| ✓ | OK |
| ℹ | Info — worth knowing, not a fault |
| ? | Unknown — state could not be read (not proof of a problem) |
| ⚠ | Warning |
| ✗ | Problem |

The checks:

| Check | What it verifies |
| --- | --- |
| Rig codec playback device | A playback device matching your rig interface exists and is active |
| Duplicate / stale codec entries | No ghost entries from USB port moves ("2- USB Audio CODEC") |
| Windows default playback device | The codec is **not** the system default (no dings over the air) |
| Windows default communication device | The codec holds neither communication role |
| Communications ducking | Set to 'Do nothing' so calls can't attenuate TX audio |
| TX (playback) format | 48000 Hz on the codec playback side (16-bit recommended) |
| RX (recording) format | 48000 Hz on the codec recording side (16-bit recommended) |
| Persisted Windows mixer state for WSJT-X/JTDX | No registry-stored mute / zero volume on the codec |
| Live WSJT-X/JTDX audio session | Where the app's live audio session is playing, and its mute/volume |
| System sounds | Windows sounds can't end up on the air |
| Windows Fast Startup | Whether "Shut down" is a real reboot on this PC |

Every ⚠/✗ finding says exactly where to fix it, and most carry a clickable link — "Open playback devices", "Open the Communications tab", "Open the volume mixer", "Open power options" — that opens that precise Windows settings surface.

### The rig device box

The field labeled **"Rig audio device name contains:"** tells Audio Doctor which Windows audio device is your rig. The default, `USB Audio CODEC`, matches SignaLink, Digirig, and most rig-integrated codecs. It's a substring match against Windows device names — if your interface is named differently, type any distinctive part of its name and click **Re-scan**.

Edits persist when you close the dialog with the **Close** button (pressing Esc discards them). The value is stored in `qso_predictor.ini` under `[AUDIO]` as `rig_device_hint`.

### Panel 2: Live TX path check

The audit reads configuration; this check watches **live audio actually flowing**. Press **Tune** in WSJT-X (or wait for a TX cycle), then click **"Check TX path"**. For 4 seconds, Audio Doctor watches the Windows peak meters at two layers — WSJT-X's per-app session and the codec endpoint itself — and reports which layer is silent, if any.

## What Each TX-Check Verdict Means

| Verdict | Meaning | Where to fix it |
| --- | --- | --- |
| **"TX audio is reaching the codec"** | Healthy — a WSJT-X session exists on the codec and samples are registering. If the rig still shows no modulation, look at the rig side (USB MOD level, DATA mode). | Rig menus, not Windows |
| **"No WSJT-X audio session on the codec"** | WSJT-X's stored output-device binding is stale (typical after a USB port change or driver event re-enumerated the codec). | Inside WSJT-X: Settings → Audio → switch Output to another device, click OK, restart WSJT-X, then switch back and click OK |
| **"WSJT-X is muted in the Windows mixer"** | The persisted per-app mute (failure mode #1) — survives reboots, invisible inside WSJT-X. | Press Tune **first**, then open the Volume mixer and unmute WSJT-X — or Settings → System → Sound → 'Reset sound devices and volumes for all apps' |
| **"WSJT-X mixer volume is near zero"** | Per-app volume at or near zero — a ducking leftover or stray mixer click, and it persists across reboots. | Press Tune **first**, then open the Volume mixer and raise the WSJT-X slider to 100% |
| **"WSJT-X is not producing audio"** | The session exists but WSJT-X is emitting silence. | Inside WSJT-X: raise the Pwr slider (bottom right) and make sure a transmission is actually in progress (Tune) |
| **"Audio is not reaching the codec"** | WSJT-X is producing audio, but nothing registers on the codec endpoint — it's routed to a different device. | WSJT-X Settings → Audio Output, and Windows per-app output routing in the Volume mixer |
| **"Not enough data to judge the TX path"** | The probe didn't see enough of a transmission. | Press Tune in WSJT-X, then run the check again |

## The Passive Silent-TX Monitor

You don't have to remember to open Audio Doctor. Whenever WSJT-X reports that it started transmitting, QSO Predictor quietly runs the same ~4-second TX-path probe on a background thread (at most once per minute). If WSJT-X claims to be transmitting but no audio session or samples reach the codec, a sticky warning appears in the status bar:

```
⚠ TX audio: <verdict> — see Diagnostics → Audio Doctor
```

The warning clears automatically on the next healthy transmission (or after 10 minutes). While an FT8web browser client is connected, the monitor stands down — in that setup the browser plays TX audio, not wsjtx.exe, so a missing WSJT-X session is expected and not a fault.

To turn the passive monitor off, add this to `qso_predictor.ini`:

```
[AUDIO]
silent_tx_monitor = false
```

## Quirks and FAQ

**Using FT8web?** When the browser client is connected, the live check automatically watches the *browser's* audio session on the codec instead of WSJT-X's, and the verdict wording adapts — start a transmission in FT8web, then run the check.

### The stale Volume mixer display (read this one)

Windows 11's Settings → System → Sound → Volume mixer page can show an app's slider **greyed out or at a wrong value even while the app is actively playing audio**. This is confirmed behavior, observed live during Audio Doctor's development: WSJT-X tuning through the codec at healthy volume while the mixer page showed it greyed out at "1".

Two consequences:

1. **Don't trust the mixer page's display.** Audio Doctor reads the live audio session directly, so when the two disagree, trust Audio Doctor's verdict.
2. **The order matters: press Tune FIRST, then open the mixer.** A mixer page opened before TX starts shows a stale, greyed-out row you can't change — and it stays that way even after TX begins, until you close and reopen it. To see or change WSJT-X's real slider: key Tune in WSJT-X, *then* open the Volume mixer.

**Q: I muted WSJT-X and the audit didn't notice — but the TX check did. Why?**

A: Windows writes the persisted per-app store lazily, and the audit can only inspect a live audio session once the app has played audio since it started — so a mute set moments ago can be invisible to the audit until WSJT-X plays again. The live TX path check reads the live session directly and always catches it: press Tune, then click "Check TX path".

**Q: Why does muting affect TX but not RX?**

A: Per-app mixer state applies to *playback*. Your RX audio is a *recording* path — a different pipeline entirely. That asymmetry is exactly why this failure is so confusing: everything you can see (decodes) works.

**Q: I rebooted and the mute was still there. How?**
A: Per-app volume and mute are stored per device in the registry and survive reboots by design. And if Fast Startup is on, your "reboot" may not even have been one — use Restart, not Shut down, when troubleshooting audio.

**Q: Why shouldn't the codec be the default communication device? I don't make calls.**
A: Your browser might, without asking you — any app opening a microphone "communications" stream counts. That both risks call audio going out over the air and arms communications ducking against WSJT-X's TX audio.

**Q: Audio Doctor says everything is fine but I still have no output on the rig.**
A: If the live TX check says "TX audio is reaching the codec", Windows has done its job — the audio made it all the way to the interface. Look rig-side next: USB MOD gain, DATA/USB-D mode selection, and the interface's own level controls.

**Q: My interface isn't called "USB Audio CODEC".**
A: Edit the "Rig audio device name contains:" box to any distinctive substring of your device's Windows name and click "Re-scan". Close with the Close button to save it.

**Q: Can Audio Doctor break anything?**
A: No. It is entirely read-only — it changes no Windows setting, ever. It tells you what's wrong and opens the right settings page; you make the change.

**Q: What does it need to run?**
A: Windows 10 or 11. Packaged installs (Microsoft Store, GitHub release) include everything. If you run from source on Windows, the `pycaw` package is required — `pip install -r requirements.txt` covers it.

## See Also

* [Help-and-Troubleshooting](https://github.com/wu2c-peter/QSO-Predictor/wiki/Help-and-Troubleshooting) — Common problems and solutions
* [Home](https://github.com/wu2c-peter/QSO-Predictor/wiki/Home) — Overview and quick start
* [Quick-Usage-Guide](https://github.com/wu2c-peter/QSO-Predictor/wiki/Quick-Usage-Guide) — Operational workflows
