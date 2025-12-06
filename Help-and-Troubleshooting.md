# Help and Troubleshooting

**Common problems and solutions for QSO Predictor v2.0.3**

---

## Installation Issues

### Windows SmartScreen Warning

**Problem:** "Windows protected your PC" warning on first run.

**Solution:**
1. Click "More info"
2. Click "Run anyway"
3. If that doesn't work, right-click the .exe → Properties → Unblock

**Why this happens:** The executable isn't code-signed. This is a common issue for open-source software.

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
- Ensure Python 3.10 or higher: `python --version`
- Install dependencies: `pip install -r requirements.txt`
- On Windows, try: `py -3.10 main_v2.py`

---

## Connection Problems

### No Decodes Appearing

**Check these in order:**

1. **WSJT-X/JTDX UDP settings:**
   - Settings → Reporting → UDP Server: `127.0.0.1`
   - Port: `2237`
   - "Accept UDP Requests" checked

2. **Using Multicast? (JTAlert, N3FJP users)**
   - If JTDX is configured for multicast (e.g., `239.0.0.2`)
   - Edit your QSO Predictor config file:
     - Windows: `%APPDATA%\QSO Predictor\qso_predictor.ini`
     - macOS: `~/Library/Application Support/QSO Predictor/qso_predictor.ini`
   - Add/edit under `[NETWORK]`:
     ```ini
     udp_ip = 239.0.0.2
     udp_port = 2237
     ```
   - QSO Predictor will join the multicast group alongside your other apps

3. **Firewall:**
   - Windows Firewall may block UDP
   - Add exception for port 2237

4. **Port conflict:**
   - Another application using port 2237?
   - See "Running with GridTracker / Other Apps" below

5. **WSJT-X/JTDX actually running:**
   - Is it decoding? Check its own display first

### Running with GridTracker / Other Apps

**Problem:** QSO Predictor and GridTracker (or JTAlert, N3FJP, etc.) both need UDP data from JTDX/WSJT-X.

**Key principle:** Each UDP port can only have one listener (unless using multicast).

**Option 1: JTDX/WSJT-X Secondary UDP (Simplest)**

```
JTDX ──► 2237 ──► GridTracker
    └──► 2238 ──► QSO Predictor
```

Setup:
1. GridTracker stays on default port 2237
2. In JTDX: Settings → Reporting → Secondary UDP Server → `127.0.0.1` port `2238`
3. In QSO Predictor: Edit → Settings → Network → Port `2238`

**Option 2: Daisy-chain Forwarding**

```
JTDX ──► 2237 ──► QSO Predictor ──► forwards to 2238 ──► GridTracker
```

Setup:
1. QSO Predictor listens on 2237 (gets data first)
2. In QSO Predictor: Settings → Network → Forward to ports: `2238`
3. Configure GridTracker to listen on 2238

**Option 3: Multicast (Advanced)**

```
JTDX ──► 239.0.0.2:2237 ──┬──► GridTracker
                         └──► QSO Predictor
```

All apps listen on the same multicast group address. Each receives a copy.

Setup:
1. In JTDX: Settings → Reporting → UDP Server → `239.0.0.2` port `2237`
2. In QSO Predictor: Settings → Network → Select "Multicast (JTAlert/N3FJP)" preset
3. Configure GridTracker for multicast (consult its documentation)

**Multicast caveats:** Can be finicky with firewalls, VPNs, or multiple network adapters. If it doesn't work, use Option 1 or 2.

**Checking for port conflicts:**

Windows command prompt:
```
netstat -ano | findstr :2237
```

If something is listed, that port is in use.

### "UDP Bound to 2237" But No Data

**Problem:** Log shows UDP binding but no decodes appear.

**Solutions:**
1. **Wrong port:** Check WSJT-X settings match QSO Predictor settings
2. **Multiple instances:** Only one program can bind a port—close other instances
3. **Network interface:** Try `0.0.0.0` instead of `127.0.0.1` in WSJT-X

### MQTT Connection Failed

**Problem:** No PSK Reporter data (perspective view empty)

**Solutions:**
1. **Internet connection:** MQTT requires internet
2. **Firewall:** MQTT uses port 1883/8883—ensure not blocked
3. **Corporate network:** Some networks block MQTT—try different network
4. **Service down:** Occasionally PSK Reporter has outages—check their website

**Note:** Local Intelligence features work without MQTT. Only target perspective requires internet.

---

## Auto-Clear Issues (v2.0.3)

### Auto-Clear Not Working

**Problem:** QSO logged but target doesn't clear

**Check:**
1. **Checkbox enabled?** Make sure "Auto-clear on QSO" is checked
2. **Callsign match?** Logged callsign must match current target (case-insensitive)
3. **UDP working?** JTDX must send QSO Logged message (Type 5)

**JTDX Settings Required:**
- Settings → Reporting → "Accept UDP Requests" must be ON
- QSO must be logged by JTDX itself (Log QSO button or auto-log)

**Test:** Log a QSO and watch console output. You should see:
```
[QSO Logged] CALLSIGN (GRID)
[Auto-clear] Target cleared after logging CALLSIGN
```

### Auto-Clear Clears Wrong Target

**Problem:** Target clears but you logged a different station

This shouldn't happen—the code checks that logged callsign matches target. If it does happen:
1. Check if JTDX is sending correct callsign in QSO Logged message
2. Report as bug with console output

---

## Local Intelligence Issues

### Bootstrap Shows 0 Stations

**Problem:** "Bootstrap complete: 0 stations analyzed"

**Causes and solutions:**

1. **No log files found:**
   - Check WSJT-X/JTDX has created ALL.TXT files
   - Default locations:
     - WSJT-X: `%LOCALAPPDATA%\WSJT-X\`
     - JTDX: `%LOCALAPPDATA%\JTDX\`
   - Files may be in dated format: `YYMMDD_ALL.TXT`

2. **Log files too old:**
   - Bootstrap only looks at last 14 days by default
   - Make sure recent operating activity exists

3. **Different installation location:**
   - Custom WSJT-X install paths not auto-detected
   - TODO: Manual path configuration coming in future update

### "Observing..." Never Changes

**Problem:** Behavior panel always shows "Observing..." even after watching a station work many QSOs.

**Possible causes:**
1. **Station doesn't CQ:** We can only track stations that CQ—if they're only answering, no data
2. **Too few observations:** Need 3+ QSOs to make a prediction
3. **Session not tracked:** Try re-selecting the target to reset tracking

### Persona Prediction Seems Wrong

**Problem:** Station classified as "Contest Op" but clearly working casually.

**Understanding:**
- Persona is based on **historical** activity traits
- Current session may differ from past behavior
- Prediction will update as we observe current session
- Confidence level indicates certainty—low confidence means uncertain

**What to do:**
- Watch the station for a few QSOs
- Live pattern detection will override historical prediction
- Confidence will increase as data accumulates

### Lookup Taking Too Long

**Problem:** Clicking a station causes multi-second delay.

**This is normal for:** First lookup of a station not in history—searches log files.

**If consistently slow:**
1. **Large log files:** ALL.TXT over 500MB takes longer
2. **Slow disk:** HDD slower than SSD
3. **Timeout:** Default 3 seconds—lookup stops and shows what was found

**Workaround:** Run bootstrap—pre-loads many stations so individual lookups are faster.

### ML Prediction Errors

**Problem:** Console shows sklearn or prediction errors

**Solution:** Delete the model files to use heuristic fallback:
```
del "%USERPROFILE%\.qso-predictor\models\*.pkl"
```

The heuristic predictor (persona-based Bayesian) works well for most users.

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
1. **Panel hidden:** View menu → Show Insights Panel
2. **Window too narrow:** Panel may be collapsed—widen window
3. **Docked differently:** Panel may have been dragged to different location

### Score Graph All Red

**Problem:** No green/good frequencies shown.

**Possible causes:**
1. **Heavy congestion:** Band actually is crowded everywhere
2. **No tier 1 data:** Target isn't uploading to PSK Reporter (score becomes gap-based)
3. **Narrow bandwidth:** All frequencies have activity

**The dotted line** indicates gap-based scoring—less reliable than solid line.

### Path Column All "No Nearby Reporters"

**Problem:** Every station shows "No Nearby Reporters"

**Causes:**
1. **Haven't transmitted yet:** Path status requires your TX to be spotted
2. **Not uploading to PSK Reporter:** Check your WSJT-X/JTDX reporting settings
3. **PSK Reporter lag:** Can take a minute for spots to appear

### Window/Column Settings Not Saving (v2.0.3)

**Problem:** Window size or column widths reset on restart

**Check:**
1. Config file is writable: `%APPDATA%\QSO Predictor\qso_predictor.ini`
2. Close application normally (not force-kill)
3. Settings are saved on clean exit

---

## Performance Issues

### High CPU Usage

**Problem:** QSO Predictor using excessive CPU

**Solutions:**
1. **Many decodes:** Heavy contest activity = more processing
2. **Stuck loop:** Try restarting application
3. **Debug logging:** If running from source, disable verbose logging

### Memory Growing Over Time

**Problem:** Memory usage keeps increasing

**Normal causes:**
- Decode history accumulates (capped at 10,000)
- Perspective data for multiple targets
- Session cache for observed stations

**If excessive:**
- Restart application
- Report issue with memory usage details

### Slow Startup

**Problem:** Application takes 30+ seconds to start

**Causes:**
1. **Antivirus scanning:** Add exception for QSO Predictor folder
2. **Network timeout:** MQTT connection attempt can delay startup
3. **Large history file:** behavior_history.json over 10MB—consider clearing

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

This removes all settings, history, and trained models. Fresh start.

### Log Files Location

**Where QSO Predictor looks for logs:**

WSJT-X:
- `%LOCALAPPDATA%\WSJT-X\ALL.TXT`
- `%LOCALAPPDATA%\WSJT-X\YYMMDD_ALL.TXT` (dated format)

JTDX:
- `%LOCALAPPDATA%\JTDX\ALL.TXT`
- `%LOCALAPPDATA%\JTDX\YYMMDD_ALL.TXT`

**Custom locations:** Not currently supported—files must be in standard locations.

---

## Reporting Issues

### How to Report a Bug

1. **Check this page first:** Problem may already be documented
2. **Collect information:**
   - QSO Predictor version (Help → About)
   - Operating system
   - WSJT-X/JTDX version
   - Steps to reproduce
   - Error messages (if running from command line)
3. **Open issue:** [GitHub Issues](https://github.com/wu2c-peter/qso-predictor/issues)

### Useful Debug Information

When reporting, include:
```
QSO Predictor version: x.x.x
OS: Windows 10/11
Python version (if from source): 3.x.x
WSJT-X/JTDX version: x.x.x
Error message (if any): ...
Steps to reproduce: ...
```

### Feature Requests

Feature requests welcome! Open a GitHub issue with:
- Clear description of desired feature
- Use case / why it would be helpful
- Any relevant examples

---

## FAQ

**Q: Does QSO Predictor transmit for me?**
A: No. It's advisory only. You control your radio through WSJT-X/JTDX.

**Q: Does it work with other modes (CW, SSB)?**
A: Currently FT8/FT4 only. The algorithms are designed for these modes.

**Q: Can I use it without internet?**
A: Yes! Local Intelligence (v2.0) works fully offline. Only target perspective requires PSK Reporter (internet).

**Q: Does it work on Mac/Linux?**
A: Running from Python source should work, but not officially tested. The .exe is Windows only.

**Q: Is my data uploaded anywhere?**
A: No. QSO Predictor only downloads PSK Reporter data. Your logs and behavior history stay local.

**Q: Why does bootstrap take 30 seconds?**
A: It's parsing up to 500,000 decodes from your log files. This is a one-time operation (or occasional re-run).

**Q: What does Auto-clear on QSO do?**
A: When you log a QSO, if the logged callsign matches your current target, the target is automatically cleared so you're ready to select the next station.

**Q: How do I clear the target manually?**
A: Press Ctrl+R or click the Clear Target button in the toolbar.

**Q: Why doesn't my target clear after logging?**
A: Check that "Auto-clear on QSO" checkbox is enabled, and that the logged callsign matches your target.

---

**73 de WU2C**
