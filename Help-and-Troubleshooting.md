# Help and Troubleshooting

**Common problems and solutions for QSO Predictor**

*Content maintained at feature level. For per-release fixes, see [release notes](https://github.com/wu2c-peter/qso-predictor/tree/main/dev-docs) and [GitHub releases](https://github.com/wu2c-peter/qso-predictor/releases).*

---

## Start With a Full Checkup (v2.7.0)

Before troubleshooting anything by hand, run **Diagnostics → Run Full
Checkup**. It passively examines the whole station — system clock vs
NTP, app configs, the UDP decode chain, serial/CAT ports and adapter
chips, OS power-management traps, and (on Windows) the TX-audio path —
and produces one report you can paste into a forum post, an email, or
an AI assistant. Findings come first, every passed check is listed, and
nothing on your system is changed, opened, or transmitted. Most of the
problems on this page are caught by it automatically.

---

## Installation Issues

### Windows SmartScreen Warning

**Problem:** "Windows protected your PC" warning on first run.

**Solution:**

1. Click "More info"
2. Click "Run anyway"
3. If that doesn't work, right-click the .exe → Properties → Unblock

**Why this happens:** The executable isn't code-signed with a recognized publisher certificate. This is a common issue for independent open-source software. SmartScreen has a "Run anyway" escape hatch, so this is an annoyance, not a blocker.

### Smart App Control (SAC) blocks QSO Predictor

**Problem:** "Smart App Control blocked an app that may be unsafe" dialog. No "Run anyway" button.

This is different from SmartScreen. Smart App Control is a stricter Windows 11 security layer that became more common on recent Windows installs. Unlike SmartScreen, SAC has no per-app exception — you cannot click through the warning.

You have two options:

**Option 1: Run from Python source.** Python scripts run through the Python interpreter, which SAC trusts. Requires Python 3.10+ and the dependencies in `requirements.txt`:

```
python main_v2.py
```

This avoids the issue entirely.

**Option 2: Disable SAC temporarily.**

Before you do this, check your Windows build: press `Win+R`, type `winver`, hit Enter.

* **Windows 11 24H2 build 26100.8246 or later, OR 25H2 build 26200.8246 or later:** Microsoft's April 2026 update added the ability to turn SAC off and back on without reinstalling Windows. You're safe to toggle.
* **Older builds:** Turning SAC off is effectively permanent — re-enabling requires a Windows reinstall. You may want to wait for a Windows update before disabling.

**Extra safety check:** Even with a qualifying build, go to Settings → Privacy & Security → Windows Security → App & Browser Control → Smart App Control settings and **look at the page before touching anything**. If you see a simple on/off toggle with no warning about reinstalling Windows, you've got the toggle capability. If you still see a reinstall warning, your device hasn't received the staged rollout flag yet — wait rather than disable.

**To disable (once you've confirmed the toggle is available):**
Windows Security → App & Browser Control → Smart App Control → Off.

Your other security layers (Windows Defender, SmartScreen, firewall) remain active.

**Why SAC blocks QSO Predictor:** SAC is primarily a reputation-based gate. New or small-audience unsigned software gets blocked until it accumulates enough positive telemetry across Microsoft's user base. QSO Predictor is currently unsigned — code signing is on the project roadmap. Every new release starts at zero reputation until signing is in place, so you may need to repeat this process on updates.

### macOS Installation

**Problem:** App won't open or shows security warning.

**Solution:** Current QSO Predictor DMGs are signed and notarized by Apple and should open without issues. If you see a warning:

1. Right-click the app → Open
2. Click "Open" in the dialog

### Application Won't Start

**Problem:** Double-clicking does nothing, or window briefly appears and closes.

**Solutions:**

1. **Run from command line** to see error messages:

   ```
   cd "path\to\QSO Predictor"
   "QSO Predictor.exe"
   ```
2. **Check for missing DLLs:** Install Visual C++ Redistributable
3. **Antivirus blocking:** Add exception for QSO Predictor folder
4. **Firewall:** Allow UDP port 2237 (for WSJT-X communication)

### Python Version Issues (Running from Source)

**Problem:** Import errors or syntax errors when running `python main_v2.py`

**Solution:**

* Ensure Python 3.10 or higher: `python --version`
* Install dependencies: `pip install -r requirements.txt`
* On Windows, try: `py -3.10 main_v2.py`

---

## Connection Problems

### No Decodes Appearing

**Check these in order:**

1. **WSJT-X/JTDX UDP settings:**

   * Settings → Reporting → UDP Server: `127.0.0.1`
   * Port: `2237`
   * "Accept UDP Requests" checked
2. **Using Multicast? (JTAlert, N3FJP users)**

   * If WSJT-X/JTDX is configured for multicast (e.g., `239.255.0.0`)
   * Edit your QSO Predictor config file:
     + Windows: `%APPDATA%\QSO Predictor\qso_predictor.ini`
     + macOS: `~/Library/Application Support/QSO Predictor/qso_predictor.ini`
   * Add/edit under `[NETWORK]`:

     ```
     udp_ip = 239.255.0.0
     udp_port = 2237
     ```
   * Pick a group address like `239.255.0.0` — WSJT-X rejects
     `x.0.0.y` forms such as `239.0.0.2` with the error
     *"MAC-ambiguous multicast groups addresses not supported"*.
3. **Firewall:** Windows Firewall may block UDP — add exception for port 2237
4. **Port conflict:** Another application using port 2237? See "Running with GridTracker" below
5. **WSJT-X/JTDX actually running:** Is it decoding? Check its own display first

**Using FT8web instead of WSJT-X/JTDX?** See [FT8web Stream Not Connecting](#ft8web-stream-not-connecting) below.

### Running with GridTracker / Other Apps

**Problem:** QSO Predictor and GridTracker (or JTAlert, N3FJP, etc.) both need UDP data.

**Key principle:** Each UDP port can only have one listener (unless using multicast).

**Full guide:** [Run WSJT-X with GridTracker, JTAlert, and your logger
at the same time](https://qsop.wu2c.net/integrations/wsjtx-udp-multicast/)
— exact settings for every app, verification steps, troubleshooting.
The short version:

**Option 1: Multicast (recommended)**

```
WSJT-X/JTDX ──► 239.255.0.0:2237 ──┬──► GridTracker
                                   ├──► QSO Predictor
                                   └──► JTAlert, loggers, ...
```

Every app subscribes to the same group independently — no app depends
on any other. In WSJT-X/JTDX: Settings → Reporting → UDP Server
`239.255.0.0`, port `2237` (avoid `x.0.0.y` addresses like
`239.0.0.2` — WSJT-X rejects them as "MAC-ambiguous").

**Option 2: Daisy-chain forwarding**

```
WSJT-X/JTDX ──► 2237 GridTracker ──► 2238 QSO Predictor
```

GridTracker receives on 2237 and forwards a copy to 2238 (its
"Forward UDP Messages" setting); QSO Predictor listens on 2238.

> ⚠️ **Do not use the "Secondary UDP Server" for this.** In both
> WSJT-X and JTDX that setting (under "Send logged QSO ADIF data" in
> JTDX) broadcasts **logged QSOs only — never decodes**. An app pointed
> at it sees completed QSOs and nothing else. Earlier versions of this
> page recommended it; that advice was wrong.

### MQTT Connection Failed

**Problem:** No PSK Reporter data (perspective view empty)

**Solutions:**

1. **Internet connection:** MQTT requires internet
2. **Firewall:** MQTT uses port 1883/8883
3. **Corporate network:** Some networks block MQTT
4. **Service down:** Occasionally PSK Reporter has outages

**Note:** Local Intelligence features work without MQTT.

**Since v2.8.1 the status bar says so:** `⚠ PSK Reporter not connected — check internet / port 1883` when the broker can't be reached, and `⚠ No MQTT spots for Ns` when the feed has stalled after connecting. Both clear automatically when spots resume. Earlier versions showed nothing — the health check was looking in the wrong place.

### "Two data sources active" Warning

**Problem:** Status bar shows `⚠ Two data sources active (WSJT-X/JTDX + FT8web) — close one to avoid conflicting data`.

**Why this happens:** QSO Predictor is receiving data from WSJT-X/JTDX over UDP *and* from a connected FT8web browser client at the same time. The two streams carry different dial frequencies, targets, and status information, and interleaving them confuses the analyzer. FT8web is meant as an alternative to WSJT-X/JTDX, not a supplement.

**Solution:** Pick one source and close the other:

* Close WSJT-X/JTDX (or stop it sending UDP to QSO Predictor's port), **or**
* Close the FT8web browser tab (or disable its External Data Stream)

The warning clears automatically once only one source is feeding data.

### FT8web Stream Not Connecting

**Problem:** FT8web is running in the browser, but QSO Predictor shows no decodes and no "FT8web connected" status message.

**Check these in order:**

1. **Listener enabled in QSO Predictor:** Settings → Network → **FT8web Browser Client (Optional)** → "Listen for FT8web data stream" must be checked. It's off by default.
2. **External Data Stream enabled in FT8web:** In the browser, FT8web Settings → External Data Stream → Enabled.
3. **URL and port match:** FT8web's stream URL must be `ws://localhost:2442` — or whatever WebSocket port you set in QSO Predictor's Network tab. The two must match.
4. **Same computer only:** QSO Predictor listens on localhost only. The browser running FT8web must be on the same machine as QSO Predictor — a URL pointing at another computer will not connect.
5. **Port conflict:** If another application already uses port 2442, QSO Predictor can't open the listener (since v2.8.1 the status bar warns `⚠ FT8web listener could not bind port 2442`; the log shows "could not bind port"). Pick a different port in both programs.
6. **Self-hosted FT8web (v2.8.1):** QSO Predictor accepts the stream only from pages served by `ft8web.ok1cdj.com`, `localhost`, or `127.0.0.1` — a browser stamps each connection with its page's origin, and anything else is refused (the log shows "rejected connection from origin"). If you run your own FT8web under another host name, add it to a comma-separated `allowed_origins` key in the `[FT8WEB]` section of `qso_predictor.ini`.
7. **Use Chrome or Edge for FT8web.** FT8web needs browser device APIs that privacy-hardened browsers (DuckDuckGo, Brave with shields up) and Firefox/Safari block or lack: Web Serial for CAT control (symptom: the COM port picker fails with "access denied"), and reliable media-device selection for the codec audio (symptom: after a page reload FT8web silently captures the wrong microphone — the waterfall moves, its status reaches QSO Predictor, but nothing ever decodes).

**How to tell it's working:** the status bar shows "FT8web connected — receiving browser decode stream" when the browser attaches. While an FT8web client is connected, the usual "No data from WSJT-X" warning is suppressed — UDP silence is expected when the browser is your source.

---

## No TX Audio? (Windows)

**Problem:** WSJT-X/JTDX decodes fine, but nothing goes out when you transmit — no modulation on the rig, nobody spotting you. RX works, TX is dead. Restarting the PC and re-selecting the audio device inside WSJT-X don't help.

**Why this happens:** Windows keeps per-app, per-device audio state that can silence WSJT-X's TX audio while showing nothing wrong inside WSJT-X — a persisted mixer mute that survives reboots, communications ducking triggered by a browser, a stale device entry after a USB port change, and more.

**Solution:** Open **Diagnostics → "Audio Doctor..."** in QSO Predictor (Windows only). It runs a read-only audit of the Windows audio path between WSJT-X/JTDX and the rig, plus a live TX-path check: press Tune in WSJT-X, click "Check TX path", and it watches the Windows peak meters for 4 seconds and reports exactly which layer is silent. Findings link to the exact Windows settings page where the fix lives — Audio Doctor itself changes nothing.

QSO Predictor also watches for this passively: if WSJT-X reports it is transmitting but no audio reaches the rig codec, the status bar shows `⚠ TX audio: ... — see Diagnostics → Audio Doctor`.

**Full background:** [Windows-Audio-Troubleshooting](https://github.com/wu2c-peter/QSO-Predictor/wiki/Windows-Audio-Troubleshooting) — the five ways Windows silently kills TX audio, what each verdict means, and why the Windows Volume mixer display can't be trusted.

---

## Target Selection Issues

### Target Won't Change When Double-Clicking in JTDX

**Problem:** You double-click station A in JTDX, then click station B in QSO Predictor. Now double-clicking station A in JTDX does nothing.

**Why this happens:** JTDX thinks it's already on station A, so it doesn't re-send the UDP message. QSO Predictor changed targets independently.

**Solution:** Use the **Sync to JTDX** button:

* Click the **⟳** button next to the target callsign
* Or click **"Sync to JTDX"** in the toolbar
* Or press **Ctrl+Y**
* Or use Edit menu → "Sync to WSJT-X/JTDX"

This forces QSO Predictor to match JTDX's current selection.

### Target Cleared Unexpectedly

**Problem:** Target keeps getting cleared when you don't want it to.

**Check:** Is "Auto-clear on QSO" checkbox enabled in the toolbar? This clears the target automatically after logging a QSO.

---

## Local Intelligence Issues

### Bootstrap Shows 0 Stations

**Problem:** "Bootstrap complete: 0 stations analyzed"

**Causes and solutions:**

1. **No log files found:** Check WSJT-X/JTDX has created ALL.TXT files
   * WSJT-X: `%LOCALAPPDATA%\WSJT-X\`
   * JTDX: `%LOCALAPPDATA%\JTDX\`
2. **Log files too old:** Bootstrap only looks at last 14 days
3. **Different installation location:** Custom paths not auto-detected

### "Observing..." Never Changes

**Problem:** Behavior panel always shows "Observing..."

**Possible causes:**

1. **Station doesn't CQ:** We can only track stations that CQ
2. **Too few observations:** Need 3+ QSOs to make a prediction
3. **Session not tracked:** Try re-selecting the target

### Lookup Taking Too Long

**Problem:** Clicking a station causes multi-second delay.

**This is normal for:** First lookup of a station not in history.

**Workaround:** Run bootstrap — pre-loads many stations so individual lookups are faster.

---

## Propagation Prediction (IONIS)

### IONIS Widget Shows "Awaiting target grid…"

**Problem:** The IONIS propagation prediction panel doesn't display a forecast.

**Cause:** IONIS requires the target's Maidenhead grid to compute a prediction. If the grid isn't available, the widget waits rather than displaying a misleading result.

**Where grids come from:**

1. UDP Status message from WSJT-X/JTDX (when you double-click a station)
2. PSK Reporter MQTT stream (when the target appears in spot data)
3. Your own manual entry (see Manual Target Entry below)

If none of these sources have provided a grid, the widget remains in its waiting state until one does.

### IONIS Prediction Disagrees with Reality

**Problem:** IONIS says OPEN but you're not getting responses (or vice versa).

IONIS predicts the ionospheric propagation *path*. Actual QSO success depends on many other factors (power, antenna, local QRM, target's listening pattern, pileup density). The vs-reality comparison panel shows recent PSK Reporter spots from your field — if your field is seeing spots to the target's region, the path is clearly open regardless of model output.

Treat IONIS as one signal among several, not as the oracle. When IONIS and PSK Reporter reality disagree, reality wins.

### Manual Target Entry

**When to use:** Target station isn't appearing in your decodes yet but you want to start gathering propagation and perspective data on them.

**How:** File menu → Manual Target Entry → enter callsign and grid. QSOP treats this as the target until cleared, same as a click-selected target.

**Caveat:** Short grids (4-character) may desync with some features that expect 6-character grids. This is handled automatically but if you see odd behavior, try entering a full 6-character grid.

---

## Display Issues

### Band Map Empty

**Problem:** No bars in the band map.

**Solutions:**

1. **No target selected:** Click a station in the decode table
2. **No perspective data:** Target area may have no PSK Reporter coverage
3. **Wrong band:** Ensure band filter matches your current band
4. **MQTT not connected:** Check connection status

### Insights Panel Missing

**Problem:** Right-side panel not visible.

**Solutions:**

1. **Panel hidden:** Tools menu → Show Local Intelligence Panel
2. **Window too narrow:** Panel may be collapsed — widen window
3. **Reset layout:** Delete config file and restart (see "Clearing All Settings")

### Window Layout Not Saving

**Problem:** Splitter positions or panel sizes reset on restart.

Window geometry, splitter positions, and dock widget sizes are saved automatically on close.

If you have issues:

* Ensure you close the app normally (not force quit)
* Check config file is writable: `%APPDATA%\QSO Predictor\qso_predictor.ini`
* On Windows, `setCorner()` must be re-applied after `restoreState()` — if dock layout looks wrong after an update, reset layout via config file deletion

---

## Performance Issues

### High CPU Usage

**Problem:** QSO Predictor using excessive CPU.

1. **Many decodes:** Heavy contest activity = more processing (normal)
2. **Stuck loop:** Try restarting application
3. **Old version:** Update to the latest release — performance has been tuned over multiple releases

### Memory Growing Over Time

**Problem:** Memory usage keeps increasing during long sessions.

Versions before v2.5.5 had a cache pruning gap that caused gradual memory growth on continuous multi-day sessions. **v2.5.5 fixed this** — memory now stays stable indefinitely.

**If you're on v2.5.5 or later and still seeing memory growth**, please [open an issue](https://github.com/wu2c-peter/qso-predictor/issues) with:

* Approximate session length when growth became noticeable
* Approximate growth rate
* Output of one `Analyzer cache health` log line (search the log file for that string)

**If you're on v2.5.4 or earlier**, update via Microsoft Store, GitHub release, or `git pull` (source).

### Slow Startup

**Problem:** Application takes 30+ seconds to start

**Causes:**

1. **Antivirus scanning:** Add exception for QSO Predictor folder
2. **Network timeout:** MQTT connection attempt can delay startup
3. **Large history file:** behavior_history.json over 10MB — consider clearing

---

## Data Issues

### Clearing History

**To reset behavior history:**

```
del "%USERPROFILE%\.qso-predictor\behavior_history.json"
```

Then run bootstrap again to rebuild.

### Clearing All Settings

**Full reset:**

```
rmdir /s /q "%USERPROFILE%\.qso-predictor"
del "%APPDATA%\QSO Predictor\qso_predictor.ini"
```

This removes all settings, history, and trained models.

### Config File Locations

| Platform | Config File |
| --- | --- |
| Windows | `%APPDATA%\QSO Predictor\qso_predictor.ini` |
| macOS | `~/Library/Application Support/QSO Predictor/qso_predictor.ini` |
| Linux | `~/.config/QSO Predictor/qso_predictor.ini` |

---

## Reporting Issues

### How to Report a Bug

1. **Check this page first:** Problem may already be documented
2. **Collect information:**
   * QSO Predictor version (Help → About)
   * Operating system
   * WSJT-X/JTDX version
   * Steps to reproduce
   * Error messages (if running from command line)
3. **Open issue:** [GitHub Issues](https://github.com/wu2c-peter/qso-predictor/issues)

### Useful Debug Information

```
QSO Predictor version: x.x.x
OS: Windows 10/11 / macOS xx.xx
WSJT-X/JTDX version: x.x.x
Error message (if any): ...
Steps to reproduce: ...
```

---

## FAQ

**Q: Does QSO Predictor transmit for me?**
A: It never transmits on its own. The one case where it touches TX
(v2.8's click-to-call): when **you** double-click a station that's
calling CQ, WSJT-X starts calling exactly as if you'd double-clicked
that decode in WSJT-X itself — governed by your own WSJT-X
"double-click on call sets Tx enable" setting. Double-clicking any
other station just fills the DX Call box and generates messages; you
press Enable TX.

**Q: Does it work with other modes (CW, SSB)?**
A: Currently FT8/FT4 only.

**Q: Can I use it without internet?**
A: Yes! Local Intelligence works fully offline. Only target perspective requires PSK Reporter.

**Q: Does it work on Mac?**
A: Yes. Current releases include a signed and notarized macOS DMG. Linux users run from source.

**Q: Is my data uploaded anywhere?**
A: No. QSO Predictor only downloads PSK Reporter data. Your logs stay local.

**Q: Why does bootstrap take 30 seconds?**
A: It's parsing up to 500,000 decodes from your log files. One-time operation.

**Q: Why doesn't double-clicking in JTDX always update the target?**
A: If you clicked a different station in QSO Predictor, JTDX thinks it's already on the original station. Use the Sync button (⟳) or Ctrl+Y to resync.

**Q: How do I reset the window layout?**
A: Delete `%APPDATA%\QSO Predictor\qso_predictor.ini` and restart.

---

## See Also

* [Home](https://github.com/wu2c-peter/QSO-Predictor/wiki/Home) — Overview and quick start
* [Quick-Usage-Guide](https://github.com/wu2c-peter/QSO-Predictor/wiki/Quick-Usage-Guide) — Operational workflows
* [QSO-Predictor-How-and-Why-It-Works](https://github.com/wu2c-peter/QSO-Predictor/wiki/QSO-Predictor-How-and-Why-It-Works) — Technical details
