# QSO Predictor

**Real-Time Tactical Assistant for FT8 & FT4**

*For per-release changes, see [release notes](https://github.com/wu2c-peter/qso-predictor/tree/main/dev-docs) and [GitHub releases](https://github.com/wu2c-peter/qso-predictor/releases).*

> This wiki covers how QSO Predictor works and how to use it. It is maintained at a feature level rather than per patch release — if you're looking for bug-fix details for a specific version, check the release notes.

---

## The Problem

You're calling a DX station. No response. Is the band dead? Is your signal too weak? Or are you buried under a pileup you can't even hear?

Today's tools show you the band from **your** perspective — who you're decoding, who's spotting you. They don't show you what's happening at the **DX station's** end.

## The Solution

QSO Predictor shows you the "view from the other end." Using PSK Reporter data, it builds a picture of band conditions at the target's location — what signals are arriving there, how crowded each frequency is, and whether your signal path is open.

The result: fewer wasted calls, smarter frequency choices, better target selection.

## QSO Predictor in Action

A real 40m FT8 QSO with **V31DL (Belize, EK57)** from Massachusetts (FN42), completed using QSO Predictor's recommendations.

### Step 1 — Target identified, all intelligence layers aligned

![QSOP detecting V31DL with all intelligence layers converging on CALL NOW](https://github.com/wu2c-peter/QSO-Predictor/wiki/images/QSOP-heardbytarget.png)

QSOP flagged V31DL with all four intelligence layers agreeing:

- **Path Intelligence:** Target decoded your signal at -17 dB — you're in their receiver
- **PSK Reporter:** Path confirmed via regional reporters
- **IONIS Propagation:** 40m FN42→EK57 **OPEN** (3,280 km, SFI 105, Kp 2)
- **Behavior:** Methodical operator, 90% confidence from 32 prior observations
- **Pileup:** Low competition (1 competitor at target)

Recommendation: **CALL NOW**.

### Step 2 — QSO confirmed

![QSOP showing completed four-message FT8 exchange with V31DL ending in RR73](https://github.com/wu2c-peter/QSO-Predictor/wiki/images/QSOP-RR73.png)

Clean four-message FT8 exchange with V31DL:

```
WU2C V31DL -15        ← V31DL replies with signal report
V31DL WU2C R+00       ← WU2C confirms with report back
WU2C V31DL RR73       ← V31DL seals the QSO
V31DL WU2C 73         ← WU2C final 73
```

Belize in the log. This is what "see the band from the DX station's perspective" looks like in practice — intelligence that tells you when to call, not just what you're hearing.

## Quick Start

QSO Predictor has three install paths: the **Microsoft Store** (Windows, easiest), a **pre-built binary** (Windows `.zip`, macOS `.dmg`), or running from **Python source** (all platforms, including Linux). Source is also the fallback when Windows Smart App Control blocks the `.exe`.

### Windows — Microsoft Store

[**Install from Microsoft Store →**](https://apps.microsoft.com/detail/9MWCW2FTB866)

One-click install, signed by Microsoft, automatic updates, no SmartScreen or Smart App Control issues. Requires Windows 10 version 1809 (October 2018 Update) or later.

This is the easiest path for most Windows users. Pick one of the options below if you can't or don't want to use the Store (e.g., Store is blocked on your network, you don't want a Microsoft account in the loop, or you want a portable install).

### Windows — pre-built binary (GitHub release)

1. Download the latest `.zip` from [Releases](https://github.com/wu2c-peter/qso-predictor/releases)
2. Extract and run `QSO Predictor.exe`
3. **First run:** Windows SmartScreen may warn — click "More info" → "Run anyway"
4. **Windows 11 with Smart App Control enabled:** SAC will block the binary with no "Run anyway" option. Install from the Microsoft Store instead (recommended), run from source (below), or see [Help-and-Troubleshooting](https://github.com/wu2c-peter/QSO-Predictor/wiki/Help-and-Troubleshooting#smart-app-control-sac-blocks-qso-predictor) for the disable-SAC path.

### macOS — pre-built binary

1. Download the latest `.dmg` from [Releases](https://github.com/wu2c-peter/qso-predictor/releases)
2. Open the DMG and drag QSO Predictor to Applications
3. The app is signed and notarized — should open without Gatekeeper warnings

### All platforms — run from source

Source is the only path on Linux, and the most reliable path anywhere when binary distribution hits platform security gates.

**Prerequisites:** Python 3.10 or higher, git.

```
git clone https://github.com/wu2c-peter/qso-predictor.git
cd qso-predictor
pip install -r requirements.txt
python main_v2.py
```

Notes:

* On Windows, if `python` points to the wrong version, use `py -3.10 main_v2.py`.
* On macOS and Linux, you may need `python3` instead of `python`, and `pip3` instead of `pip`.
* **Virtual environments:** strongly recommended on macOS/Linux (where system Python is tangled up with the OS), optional on Windows (where Python installs are cleanly per-user). To use one:

  ```
  python -m venv venv
  # Activate: macOS/Linux
  source venv/bin/activate
  # Activate: Windows
  venv\Scripts\activate
  # Then:
  pip install -r requirements.txt
  python main_v2.py
  ```
* Running from source bypasses Windows SmartScreen and Smart App Control entirely, because the trusted Python interpreter is doing the executing, not an unsigned QSOP binary.

### Configure WSJT-X / JTDX (all install methods)

Once QSO Predictor is running:

1. In WSJT-X or JTDX: **Settings → Reporting → UDP Server** = `127.0.0.1`, **Port** = `2237`
2. Ensure "Accept UDP Requests" is checked
3. Start decoding — select a target station in QSO Predictor's decode table to see their perspective

**Using FT8web instead?** QSO Predictor can alternatively take its data from [FT8web](https://ft8web.ok1cdj.com/), a browser-based FT8/FT4 client — no WSJT-X/JTDX needed. See the [Quick Usage Guide](https://github.com/wu2c-peter/QSO-Predictor/wiki/Quick-Usage-Guide#alternative-use-ft8web-instead-of-wsjt-xjtdx) for setup.

## Understanding the Display

![QSO Predictor main window showing decode table, band map with target perspective, score graph, and insights panel with IONIS propagation prediction](https://github.com/wu2c-peter/QSO-Predictor/wiki/images/QSOP-full-window-overview.png)

QSO Predictor's main window brings together five things on one screen: the decode table with path status per station, the target view (band map) showing what the target station hears, the scoring curve, the insights panel with behavior and strategy, and the IONIS propagation prediction. The sections below walk through each one.

The band map has three sections:

### Top Section: Target Perspective

What the target station (and nearby stations) are hearing. Color-coded by geographic proximity:

| Color | Source | Meaning |
| --- | --- | --- |
| **Cyan** | Target Station | Signals the target is actually decoding |
| **Bright Blue** | Same Grid | Stations in same 4-char grid hear these |
| **Medium Blue** | Same Field | Stations in same 2-char field hear these |
| **Dark Blue** | Global | Background activity (less relevant) |

Cyan bars show **count numbers** indicating how many signals are stacked at each frequency:

| Count | Bar Color | Label | What It Means |
| --- | --- | --- | --- |
| **1-3** | Bright Cyan | Cyan | **Ideal** — proven frequency, not saturated |
| **4-5** | Cyan-Blue | Yellow | Warning — getting crowded |
| **6+** | Dim Blue | Orange | Crowded — decoder performance degrades |

### Middle Section: Score Graph

A visual representation of the recommendation algorithm's scoring across all frequencies.

| Score | Color | Meaning |
| --- | --- | --- |
| 85-100 | Green | Excellent — proven with 1-3 signals |
| 60-84 | Cyan | Good — proven or clear gap |
| 40-59 | Yellow | Moderate — unproven or light congestion |
| 20-39 | Orange | Poor — crowded area |
| 0-19 | Red | Avoid — blocked or edge |

**Line style matters:**

* **Solid line** = Algorithm has tier1 (proven) data
* **Dotted line** = Gap-based scoring only (no perspective data)

### Bottom Section: Your Local Decodes

What your radio is receiving, color-coded by signal strength:

| Color | SNR | Meaning |
| --- | --- | --- |
| Green | > 0 dB | Strong |
| Yellow | -10 to 0 dB | Medium |
| Red | < -10 dB | Weak |

## The Overlay Lines

| Line | Color | Meaning |
| --- | --- | --- |
| Target | Magenta | Target station's TX frequency |
| TX | Yellow (dotted) | Your current TX frequency |
| Rec | Green | Recommended TX frequency |

## Click-to-Set Frequency

Click anywhere on the band map to manually set the recommended frequency. The green line jumps to your click position and dwells for 3 seconds (countdown shown), then resumes auto-calculation.

Use this to read off a specific frequency from the Rec display for manual entry into JTDX.

## The Path Column

The decode table's **Path** column shows whether your signal reaches each station's area:

| Status | Color | Meaning |
| --- | --- | --- |
| **CONNECTED** | Cyan | Target has decoded YOUR signal — call them! |
| **Path Open** | Green | Stations near target heard you — path confirmed |
| **No Path** | Orange | Reporters exist but haven't heard you |
| **No Nearby Reporters** | Gray | No data from that region |

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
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
   * Look for cyan bars with counts of **1-3** (ideal frequencies)
   * Check the score graph for green peaks
   * Avoid areas with counts of **6+** (crowded)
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

* [Quick-Usage-Guide](https://github.com/wu2c-peter/QSO-Predictor/wiki/Quick-Usage-Guide) — Operational workflows
* [QSO-Predictor-How-and-Why-It-Works](https://github.com/wu2c-peter/QSO-Predictor/wiki/QSO-Predictor-How-and-Why-It-Works) — Technical details
* [Doesn't PSK Reporter already do this?](https://github.com/wu2c-peter/QSO-Predictor/wiki/Doesnt-PSK-Reporter-Already-Do-This) — What QSOP adds over the pskreporter.info map
* [Help-and-Troubleshooting](https://github.com/wu2c-peter/QSO-Predictor/wiki/Help-and-Troubleshooting) — Common problems and solutions
* [Windows-Audio-Troubleshooting](https://github.com/wu2c-peter/QSO-Predictor/wiki/Windows-Audio-Troubleshooting) — No TX audio on Windows? How Audio Doctor finds the culprit

## Links

* [Microsoft Store listing](https://apps.microsoft.com/detail/9MWCW2FTB866)
* [GitHub Repository](https://github.com/wu2c-peter/qso-predictor)
* [Download Latest Release](https://github.com/wu2c-peter/qso-predictor/releases)
* [Discussions](https://github.com/wu2c-peter/qso-predictor/discussions)
