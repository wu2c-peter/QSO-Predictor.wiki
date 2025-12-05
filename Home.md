# QSO Predictor

**Real-Time Tactical Assistant for FT8 & FT4**

*Version 2.0 — The Local Intelligence Update*

## The Core Idea

You're calling a DX station. No response. Is the band dead? Is your signal too weak? Or are you buried under a pileup you can't even hear?

**QSO Predictor shows you the "view from the other end."**

While other tools show the band from *your* perspective, QSO Predictor shows what's happening at the *DX station's* location—what signals are arriving there, how crowded each frequency is, and now in v2.0, how that operator typically picks who to answer.

## What's New in Version 2.0

### Local Intelligence

The headline feature: a system that learns from your operating history to predict DX station behavior.

**Persona-Based Prediction:** The system classifies operators into behavioral profiles:

| Persona | Behavior | Your Strategy |
|---------|----------|---------------|
| **Contest Op** | Picks loudest, high rate | Maximize signal strength |
| **Auto-Seq Runner** | Methodical, steady pace | Be patient, stay in queue |
| **Casual Op** | Relaxed, random picking | Persistence over power |
| **DX Hunter** | Chases rare calls, low completion | Your prefix may matter |
| **Big Gun** | High rate despite pileups | Signal strength critical |

**Activity Tracking:**
- QSO rate (contacts per minute)
- Completion rate (% ending with 73)
- Session patterns
- Picking behavior (loudest vs. methodical vs. random)

### Purist Mode

Some operators prefer not to rely on internet services during operation—whether for contest ethics, personal preference, or portable operating. 

**Version 2.0 enables fully offline operation:**
- Analyzes your ALL.TXT history locally
- Predicts behavior without PSK Reporter
- No internet required for Local Intelligence features

### Insights Panel

New right-side panel showing real-time tactical intelligence:
- **Pileup Status:** Caller count, your rank
- **Target Behavior:** Pattern, confidence, persona
- **Success Prediction:** Probability with key factors
- **Strategy:** CALL NOW / WAIT / TRY LATER

## Quick Start

1. Download from [Releases](https://github.com/wu2c-peter/qso-predictor/releases)
2. Run `QSO Predictor.exe`
3. Configure WSJT-X/JTDX: UDP Server = `127.0.0.1`, Port = `2237`
4. **Initialize Local Intelligence:** Tools → Train Models → Bootstrap from Logs
5. Start operating—select targets to see predictions

## Understanding the Display

### Band Map (Three Sections)

**Top - Target Perspective:**
What the target station (and nearby stations) are hearing.
- Cyan = Target's direct decodes (best intel)
- Bright Blue = Same grid square
- Medium Blue = Same field
- Dark Blue = Global (background)

**Middle - Score Graph:**
Algorithm's frequency scoring (green = best, red = avoid).
- Solid line = proven data available
- Dotted line = gap-based estimate

**Bottom - Your Local Decodes:**
What your radio is receiving (green/yellow/red by SNR).

### Overlay Lines

| Line | Color | Meaning |
|------|-------|---------|
| Target | Magenta | Target's TX frequency |
| TX | Yellow (dotted) | Your TX frequency |
| Rec | Green | Recommended TX frequency |

### Path Column

| Status | Meaning |
|--------|---------|
| **CONNECTED** | Target decoded you—call now! |
| **Path Open** | Nearby stations heard you |
| **No Path** | Reporters exist, haven't heard you |
| **No Nearby Reporters** | No data from that region |

## How It Complements Other Tools

| Tool | Shows | QSO Predictor Adds |
|------|-------|-------------------|
| **PSK Reporter** | Who heard you | What the *target* hears |
| **RBN** | Your signal getting out | Path to *specific* stations |
| **GridTracker** | Maps and alerts | Target perspective + behavior prediction |
| **WSJT-X/JTDX** | Decodes | Tactical intelligence for *when* and *where* to call |

## See Also

- [[Quick-Usage-Guide]] — Operational workflows and scenarios
- [[QSO-Predictor-How-and-Why-It-Works]] — Technical details and algorithms
- [[Help-and-Troubleshooting]] — Common problems and solutions

## Links

- [GitHub Repository](https://github.com/wu2c-peter/qso-predictor)
- [Download Latest Release](https://github.com/wu2c-peter/qso-predictor/releases)
- [Report Issues](https://github.com/wu2c-peter/qso-predictor/issues)

**73 de WU2C**
