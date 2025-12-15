# QSO Predictor

**Real-Time Tactical Assistant for FT8 & FT4**

*Version 2.0.6*

---

## What's New in v2.0.6

### Performance
- **Fixed:** Severe CPU usage on macOS (reduced from 38% to 6% at idle)

### UI Improvements
- **New:** Sync to WSJT-X/JTDX button — syncs target when selections diverge
- **New:** Window layout persistence — splitter positions and panel sizes now remembered
- **New:** Keyboard shortcut Ctrl+Y for quick sync

### Bug Fixes
- **Fixed:** "Check for Updates" now works in packaged builds
- **Fixed:** macOS version display showing "0.0.0"

---

## The Problem

You're calling a DX station. No response. Is the band dead? Is your signal too weak? Or are you buried under a pileup you can't even hear?

Today's tools show you the band from **your** perspective — who you're decoding, who's spotting you. They don't show you what's happening at the **DX station's** end.

## The Solution

QSO Predictor shows you the "view from the other end." Using PSK Reporter data, it builds a picture of band conditions at the target's location — what signals are arriving there, how crowded each frequency is, and whether your signal path is open.

The result: fewer wasted calls, smarter frequency choices, better target selection.

## Quick Start

### Windows
1. Download the latest `.zip` from [Releases](https://github.com/wu2c-peter/qso-predictor/releases)
2. Extract and run `QSO Predictor.exe`
3. **First run:** Windows SmartScreen may warn — click "More info" → "Run anyway"

### macOS
1. Download the latest `.dmg` from [Releases](https://github.com/wu2c-peter/qso-predictor/releases)
2. Open the DMG and drag QSO Predictor to Applications
3. The app is signed and notarized — should open without Gatekeeper warnings

### Both Platforms
4. Configure WSJT-X/JTDX: Settings → Reporting → UDP Server = `127.0.0.1`, Port = `2237`
5. Start decoding — select a target station to see their perspective

## Understanding the Display

The band map has three sections:

### Top Section: Target Perspective

What the target station (and nearby stations) are hearing. Color-coded by geographic proximity:

| Color | Source | Meaning |
|-------|--------|---------|
| **Cyan** | Target Station | Signals the target is actually decoding |
| **Bright Blue** | Same Grid | Stations in same 4-char grid hear these |
| **Medium Blue** | Same Field | Stations in same 2-char field hear these |
| **Dark Blue** | Global | Background activity (less relevant) |

Cyan bars show **count numbers** indicating how many signals are stacked at each frequency:

| Count | Bar Color | Label | What It Means |
|-------|-----------|-------|---------------|
| **1-3** | Bright Cyan | Cyan | **Ideal** — proven frequency, not saturated |
| **4-5** | Cyan-Blue | Yellow | Warning — getting crowded |
| **6+** | Dim Blue | Orange | Crowded — decoder performance degrades |

### Middle Section: Score Graph

A visual representation of the recommendation algorithm's scoring across all frequencies.

| Score | Color | Meaning |
|-------|-------|---------|
| 85-100 | Green | Excellent — proven with 1-3 signals |
| 60-84 | Cyan | Good — proven or clear gap |
| 40-59 | Yellow | Moderate — unproven or light congestion |
| 20-39 | Orange | Poor — crowded area |
| 0-19 | Red | Avoid — blocked or edge |

**Line style matters:**
- **Solid line** = Algorithm has tier1 (proven) data
- **Dotted line** = Gap-based scoring only (no perspective data)

### Bottom Section: Your Local Decodes

What your radio is receiving, color-coded by signal strength:

| Color | SNR | Meaning |
|-------|-----|---------|
| Green | > 0 dB | Strong |
| Yellow | -10 to 0 dB | Medium |
| Red | < -10 dB | Weak |

## The Overlay Lines

| Line | Color | Meaning |
|------|-------|---------|
| Target | Magenta | Target station's TX frequency |
| TX | Yellow (dotted) | Your current TX frequency |
| Rec | Green | Recommended TX frequency |

## Click-to-Set Frequency

Click anywhere on the band map to manually set the recommended frequency. The green line jumps to your click position and dwells for 3 seconds (countdown shown), then resumes auto-calculation.

Use this to read off a specific frequency from the Rec display for manual entry into JTDX.

## The Path Column

The decode table's **Path** column shows whether your signal reaches each station's area:

| Status | Color | Meaning |
|--------|-------|---------|
| **CONNECTED** | Cyan | Target has decoded YOUR signal — call them! |
| **Path Open** | Green | Stations near target heard you — path confirmed |
| **No Path** | Orange | Reporters exist but haven't heard you |
| **No Nearby Reporters** | Gray | No data from that region |

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Ctrl+R** | Clear target selection |
| **Ctrl+Y** | Sync target to WSJT-X/JTDX |
| **Ctrl+S** | Open Settings |
| **F1** | Open Documentation |
| **F5** | Force refresh spots |

## Basic Workflow

1. **Start QSO Predictor** and let it connect to WSJT-X/JTDX
2. **Wait for decodes** to populate the table
3. **Select a target** — click a row or double-click in WSJT-X/JTDX
4. **Read the band map:**
   - Look for cyan bars with counts of **1-3** (ideal frequencies)
   - Check the score graph for green peaks
   - Avoid areas with counts of **6+** (crowded)
5. **Check the Path column** — CONNECTED or Path Open means you have a chance
6. **Set your TX frequency** to a high-scoring spot

## Pro Tips

1. **Watch the count numbers.** Cyan bars showing "1", "2", or "3" are your best bets.
2. **Use the score graph.** Green peaks = algorithm's top recommendations.
3. **Solid vs dotted matters.** Trust solid-line scores more than dotted (gap-based guessing).
4. **Click to explore.** Click the band map to read off specific frequencies.
5. **CONNECTED is gold.** If Path shows CONNECTED, the target already heard you — call!
6. **Proven > Empty.** A frequency where the target IS decoding (1-3 signals) beats an empty gap.
7. **Use Sync button.** If you clicked in QSO Predictor but want to return to JTDX's selection, click ⟳ or press Ctrl+Y.

## See Also

- [Quick-Usage-Guide](Quick-Usage-Guide) — Operational workflows
- [QSO-Predictor-How-and-Why-It-Works](QSO-Predictor-How-and-Why-It-Works) — Technical details
- [Help-and-Troubleshooting](Help-and-Troubleshooting) — Common problems and solutions

## Links

- [GitHub Repository](https://github.com/wu2c-peter/qso-predictor)
- [Download Latest Release](https://github.com/wu2c-peter/qso-predictor/releases)
- [Discussions](https://github.com/wu2c-peter/qso-predictor/discussions)
