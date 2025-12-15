# Help and Troubleshooting

**Common problems and solutions for QSO Predictor v2.0.6**

---

## Installation Issues

### Windows SmartScreen Warning

**Problem:** "Windows protected your PC" warning on first run.

**Solution:**
1. Click "More info"
2. Click "Run anyway"
3. If that doesn't work, right-click the .exe → Properties → Unblock

**Why this happens:** The executable isn't code-signed. This is a common issue for open-source software.

### macOS Installation

**Problem:** App won't open or shows security warning.

**Solution:** The v2.0.6 DMG is signed and notarized by Apple. It should open without issues. If you see a warning:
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

3. **Firewall:** Windows Firewall may block UDP — add exception for port 2237

4. **Port conflict:** Another application using port 2237? See "Running with GridTracker" below

5. **WSJT-X/JTDX actually running:** Is it decoding? Check its own display first

### Running with GridTracker / Other Apps

**Problem:** QSO Predictor and GridTracker (or JTAlert, N3FJP, etc.) both need UDP data.

**Key principle:** Each UDP port can only have one listener (unless using multicast).

**Option 1: Secondary UDP (Simplest)**
```
JTDX ──► 2237 ──► GridTracker
    └──► 2238 ──► QSO Predictor
```
1. GridTracker stays on default port 2237
2. In JTDX: Settings → Reporting → Secondary UDP Server → `127.0.0.1` port `2238`
3. In QSO Predictor: Edit → Settings → Network → Port `2238`

**Option 2: Multicast**
```
JTDX ──► 239.0.0.2:2237 ──┬──► GridTracker
                         └──► QSO Predictor
```
All apps listen on same multicast address.

### MQTT Connection Failed

**Problem:** No PSK Reporter data (perspective view empty)

**Solutions:**
1. **Internet connection:** MQTT requires internet
2. **Firewall:** MQTT uses port 1883/8883
3. **Corporate network:** Some networks block MQTT
4. **Service down:** Occasionally PSK Reporter has outages

**Note:** Local Intelligence features work without MQTT.

---

## Target Selection Issues

### Target Won't Change When Double-Clicking in JTDX

**Problem:** You double-click station A in JTDX, then click station B in QSO Predictor. Now double-clicking station A in JTDX does nothing.

**Why this happens:** JTDX thinks it's already on station A, so it doesn't re-send the UDP message. QSO Predictor changed targets independently.

**Solution (v2.0.6):** Use the **Sync to JTDX** button:
- Click the **⟳** button next to the target callsign
- Or click **"Sync to JTDX"** in the toolbar
- Or press **Ctrl+Y**
- Or use Edit menu → "Sync to WSJT-X/JTDX"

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
   - WSJT-X: `%LOCALAPPDATA%\WSJT-X\`
   - JTDX: `%LOCALAPPDATA%\JTDX\`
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

**Fixed in v2.0.6:** Window geometry, splitter positions, and dock widget sizes are now saved automatically.

If still having issues:
- Ensure you close the app normally (not force quit)
- Check config file is writable: `%APPDATA%\QSO Predictor\qso_predictor.ini`

---

## Performance Issues

### High CPU Usage

**Problem:** QSO Predictor using excessive CPU.

**Fixed in v2.0.6:** CPU usage reduced from 38% to 6% at idle on macOS. If still experiencing issues:

1. **Many decodes:** Heavy contest activity = more processing (normal)
2. **Stuck loop:** Try restarting application
3. **Old version:** Update to v2.0.6 or later

### Memory Growing Over Time

**Problem:** Memory usage keeps increasing

**Normal causes:**
- Decode history accumulates (capped at 10,000)
- Perspective data for multiple targets
- Session cache for observed stations

**If excessive:** Restart application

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
|----------|-------------|
| Windows | `%APPDATA%\QSO Predictor\qso_predictor.ini` |
| macOS | `~/Library/Application Support/QSO Predictor/qso_predictor.ini` |
| Linux | `~/.config/QSO Predictor/qso_predictor.ini` |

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
A: No. It's advisory only. You control your radio through WSJT-X/JTDX.

**Q: Does it work with other modes (CW, SSB)?**
A: Currently FT8/FT4 only.

**Q: Can I use it without internet?**
A: Yes! Local Intelligence works fully offline. Only target perspective requires PSK Reporter.

**Q: Does it work on Mac?**
A: Yes! v2.0.6 includes a signed and notarized macOS DMG.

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

- [Home](Home) — Overview and quick start
- [Quick-Usage-Guide](Quick-Usage-Guide) — Operational workflows
- [QSO-Predictor-How-and-Why-It-Works](QSO-Predictor-How-and-Why-It-Works) — Technical details
