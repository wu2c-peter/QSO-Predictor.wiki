# Quick Usage Guide

**Operational workflows for QSO Predictor**

*Content current as of v2.8.1 (September 2026). For version-specific changes, see the [Releases page](https://github.com/wu2c-peter/QSO-Predictor/releases).*

## First-Time Setup

### 1. Install and Configure

1. Install QSO Predictor. See [Home](Home#quick-start) for platform-specific install paths — pre-built binaries for Windows and macOS, or run from Python source on any platform (including Linux).
2. Launch QSO Predictor.
3. Configure your logging program:
   - **WSJT-X:** Settings → Reporting → UDP Server = `127.0.0.1`, Port = `2237`
   - **JTDX:** Settings → Reporting → UDP Server = `127.0.0.1`, Port = `2237`
4. Set your callsign: File → Settings → My Callsign

### Alternative: Use FT8web Instead of WSJT-X/JTDX

QSO Predictor can take its data from [FT8web](https://ft8web.ok1cdj.com/) — OK1CDJ's browser-based FT8/FT4 client — instead of WSJT-X/JTDX, via FT8web's External Data Stream feature. Use one source at a time: WSJT-X/JTDX **or** FT8web, not both.

**In QSO Predictor:**

1. File → Settings → **Network** tab
2. Under **FT8web Browser Client (Optional)**, check **"Listen for FT8web data stream"**
3. Leave the WebSocket port at the default `2442` unless another app is using it

**In FT8web (browser on the same computer):**

1. Settings → **External Data Stream**
2. Set **Enabled**
3. URL: `ws://localhost:2442` (the port must match QSO Predictor's setting)

The status bar shows "FT8web connected" once the browser attaches. From there, everything works exactly as it does with WSJT-X/JTDX — decode table, target selection, band map, behavior tracking.

**Downstream apps keep working:** everything received from FT8web is re-broadcast as standard WSJT-X UDP packets to the forward ports configured in the same Network tab, so GridTracker, JTAlert, and loggers see a normal WSJT-X stream even though a browser can't send UDP itself.

**Don't run both sources at once:** if WSJT-X/JTDX and an FT8web client are both active, QSO Predictor shows a "Two data sources active" warning — the two streams carry conflicting dial-frequency and status data. Close one. See [Help and Troubleshooting](Help-and-Troubleshooting#two-data-sources-active-warning).

### 2. Initialize Local Intelligence

**This step is essential for behavior prediction features:**

1. Go to **Tools → Bootstrap Behavior**
2. Click **"Start Bootstrap"**
3. Wait 10-30 seconds (analyzes last 14 days of ALL.TXT)
4. You'll see: stations analyzed, persona distribution

**What bootstrap does:**
- Scans your WSJT-X/JTDX log files
- Builds behavioral profiles for stations you've observed
- Enables persona-based prediction for those stations

**Re-run bootstrap** after major operating sessions to update profiles.

---

## Basic Operating Workflow

### Step 1: Select a Target

**Three ways to select:**
- Click a row in QSO Predictor's decode table
- Double-click a decode in WSJT-X/JTDX (updates automatically)
- When someone answers your CQ, they become the target automatically

**To clear target:**
- Press **Ctrl+R**
- Click the **Clear Target** button in toolbar
- Enable **Auto-clear on QSO** to clear automatically after logging

### Step 2: Read the Band Map

**Top section (Target Perspective):**
- Shows what the target station's region hears
- Cyan bars = signals the target is actually decoding
- Count numbers show signal density (1-3 ideal, 6+ crowded)

**Middle section (Score Graph):**
- Green peaks = algorithm's top recommendations
- Solid line = based on proven data
- Dotted line = gap-based estimate (less certain)

**Bottom section (Your Decodes):**
- What your radio is receiving
- Cross-reference with top to find clear spots

### Step 3: Check the IONIS Propagation Panel

The IONIS panel shows the predicted propagation state between your location and the target's grid. It classifies the path as:

- **STRONG** — path is wide open; propagation is not the limiter
- **OPEN** — usable path; moderate conditions
- **MARGINAL** — weak path; requires good operating and some luck
- **CLOSED** — model predicts the path is not viable right now

The vs-reality comparison shows recent PSK Reporter spots from your field to the target's region. When IONIS and reality disagree, trust reality.

Use IONIS as one input among several. A STRONG path with a heavy pileup and an unlucky picking pattern can still fail; a MARGINAL path with a clean frequency and a responsive target can still succeed.

### Step 4: Check the Insights Panel

**Pileup Status:**
- How many callers are competing
- Your rank if you're calling
- "Calling (clear)" = you're the only one visible

**Target Behavior:**
- Pattern: Loudest First / Methodical / Random
- Confidence bar: How certain is the prediction?
- Source: Live (from current session), Historical (from logs), Persona (inferred)

**Success Prediction:**
- Probability percentage
- Key factors affecting your odds

**Strategy Recommendation:**
- **CALL NOW:** Conditions favorable, go for it
- **WAIT:** Pileup too heavy or poor timing
- **TRY LATER:** Path issues or target busy

### Step 5: Choose Your Frequency

**The green line** shows the recommended TX frequency.

**Click-to-Set:** Click anywhere on the band map to manually set frequency. Green line jumps there for 3 seconds, then resumes auto-calculation.

**Reading the Rec display:** Shows Hz offset. Enter this manually in JTDX if needed.

**Scoring context:** QSOP's scoring engine evaluates every 60 Hz slot across the passband, combining reporter activity (proven signals), gap detection (empty but plausibly clear), local busy state, and band edge clearance. Hover over the score section to see why each slot scored the way it did.

### Step 6: Time Your Call

Use the strategy recommendation plus your own judgment:
- CONNECTED status = immediate priority
- Low pileup + good path = call now
- Heavy pileup + weak signal = consider waiting

### Step 7: After the QSO

**With Auto-clear ON:**
- Target clears automatically when JTDX/WSJT-X logs the QSO
- Ready to select your next target immediately

**With Auto-clear OFF:**
- Target remains selected after logging
- Use Ctrl+R or Clear Target button when ready to move on
- Useful when you want to review the completed QSO

---

## Clear Target Feature

### When to Clear Target

- After completing a QSO (automatic with Auto-clear)
- When you want to stop calling a station
- To reset the display and look for new targets
- When target goes QRT or stops responding

### How to Clear Target

| Method | When to Use |
|--------|-------------|
| **Auto-clear checkbox** | Best for contest/rapid operation |
| **Ctrl+R shortcut** | Quick manual clear without mouse |
| **Clear Target button** | Visual option in toolbar |

### What Clearing Does

- Resets target callsign and grid
- Clears dashboard and band map highlights
- Clears Local Intelligence tracking
- Ready for next target selection

---

## Auto-Clear on QSO

### How It Works

1. Enable the **"Auto-clear on QSO"** checkbox in toolbar
2. Work a station normally in JTDX/WSJT-X
3. When the QSO is logged, QSO Predictor detects the UDP message
4. If the logged callsign matches your target, target is cleared

### When to Use Auto-Clear

**Enable for:**
- Contest operation (rapid QSO turnover)
- DX hunting (work and move on)
- General operating (keeps display fresh)

**Disable for:**
- Reviewing QSO details after logging
- Troubleshooting (want to see what happened)
- When you might call the same station again

### Setting Persists

Your Auto-clear preference is saved and restored between sessions.

---

## Tactical Scenarios

### Scenario: Target is a "Contest Op"

**Signs:**
- Pattern shows "Loudest First"
- High QSO rate
- Persona: "Contest Op"

**Your strategy:**
- Maximize your signal strength
- Power and antenna matter most
- If you're weak, wait for pileup to thin
- Consider timing at the edge of good propagation when big guns fade

### Scenario: Target is "Methodical"

**Signs:**
- Pattern shows "Methodical" or "Low → High"
- Steady QSO rate
- Works callers in frequency order

**Your strategy:**
- Be patient—they'll get to you
- Persistence beats power
- Don't chase the frequency; pick a spot and stay
- Watch for their sweep pattern — since v2.8.1 the band map's green line already leans toward where the sweep will arrive next ("High → Low" favours the top of the passband), so trusting the recommendation beats guessing

### Scenario: Target is "Random/Fair"

**Signs:**
- Pattern shows "Random"
- No clear frequency or SNR preference

**Your strategy:**
- Equal opportunity for all
- Persistence is key
- Being loud doesn't guarantee priority
- May be using auto-sequence and picking randomly

### Scenario: Unknown Station

**What you'll see:**
- "Observing..." in the behavior panel
- Low or no confidence
- System is watching their current session

**What to do:**
- Watch the first 3-5 QSOs
- Pattern detection kicks in automatically
- Confidence will increase as data accumulates
- Persona matching provides baseline prediction

### Scenario: "No Nearby Reporters"

**What it means:**
- No PSK Reporter data from target's region
- Can't verify path status
- Target perspective may be limited

**What to do:**
- Check if target uploads to PSK Reporter (many don't)
- Rely on Local Intelligence (behavior prediction still works)
- Use field-level or global perspective as approximation
- Consider this a "blind" call with unknown competition

### Scenario: Heavy Pileup (7+ callers)

**Signs:**
- Pileup status shows "HIGH" or "PILEUP"
- Many cyan bars at target's frequency
- Counts of 6+ at popular frequencies

**Your strategy:**
- Find frequencies with counts of 1-3 instead
- Consider waiting for pileup to thin
- Check if you have any path advantage (CONNECTED or Path Open)
- Time your calls for propagation peaks

---

## Advanced Techniques

### Manual Target Entry

**When to use:** You want to start gathering propagation and perspective data for a target station before they appear in your decodes — for example, a scheduled sked, a DXpedition you're about to chase, or a station whose grid you know from spotting networks.

**How:**
1. File menu → Manual Target Entry
2. Enter the callsign
3. Enter the Maidenhead grid (4- or 6-character)
4. Confirm

QSOP treats the manual entry exactly like a click-selected target. The band map, IONIS prediction, and path status all populate as if you'd double-clicked the station in the decode table.

**Clearing manual target:** Same as any other target — Ctrl+R, the Clear Target button, or let Auto-clear handle it after logging.

### Using Purist Mode

For offline operation (contests, portable, or preference):

1. **Bootstrap first** while you have internet
2. Local Intelligence works entirely offline
3. PSK Reporter features will be disabled
4. Behavior predictions continue from historical data

### Click-to-Explore Frequencies

1. Click anywhere on the band map
2. Green line jumps to that frequency
3. Rec display shows the Hz value
4. Countdown shows dwell time (3 seconds)
5. Manual entry into JTDX if auto-TX not configured

### Interpreting Confidence Levels

**High confidence (>70%):**
- Based on multiple observations
- Historical data or live session
- Trust the prediction

**Medium confidence (40-70%):**
- Limited data or persona-based
- Use as guidance, not certainty
- Watch for confirmation

**Low confidence (<40%):**
- Few observations
- Inferred from similar stations
- Treat as educated guess

### Re-running Bootstrap

**When to re-bootstrap:**
- After major contests
- After DXpedition activity
- Weekly for active operators
- When predictions seem stale

**How:**
- Tools → Bootstrap Behavior
- Takes 10-30 seconds
- Updates all behavioral profiles

---

## Pro Tips

1. **CONNECTED is gold.** If Path shows CONNECTED, drop everything and call—the target already decoded you.
2. **Count numbers matter.** Frequencies showing "1", "2", or "3" are ideal. "6+" means saturation—avoid.
3. **Solid vs dotted.** Solid score line = proven data. Trust it more than dotted (gap-based guessing).
4. **Persona predicts behavior.** A Contest Op will almost always pick the loudest signal. Adjust strategy accordingly.
5. **Click to read frequencies.** Click the band map to set the green line, then read the exact Hz from the Rec display.
6. **Bootstrap regularly.** Fresh data means better predictions. Re-run after active periods.
7. **Watch the pattern evolve.** Unknown stations start as "Observing..." but classification improves with each QSO you witness.
8. **Use the Path column.** Sort by Path to find stations where you have confirmed propagation.
9. **Enable Auto-clear.** For rapid operation, let QSO Predictor clear targets automatically after logging.
10. **Ctrl+R is your friend.** Quick way to reset and start fresh without reaching for the mouse.

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Ctrl+R | Clear target selection |
| Ctrl+S | Open Settings |
| F5 | Refresh display |

---

**73 de WU2C**
