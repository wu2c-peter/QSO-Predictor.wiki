# How and Why It Works

**Technical deep-dive into QSO Predictor's algorithms and architecture**

*Content current as of v2.8.1 (September 2026). For per-release changes, see the [Releases page](https://github.com/wu2c-peter/QSO-Predictor/releases).*

## The Core Problem

When you're calling a DX station, you face a fundamental information asymmetry: you know what you're hearing, but you don't know what the DX station is experiencing. They might be:

- Decoding a massive pileup you can't hear
- Dealing with local QRM on your frequency
- Running auto-sequence and picking callers you can't predict
- Deliberately choosing weak signals for "fairness"

QSO Predictor addresses this by building a picture of **the target's RF environment** and **predicting their behavior**.

---

## Part 1: Target Perspective Engine

### Geographic Tiering

PSK Reporter aggregates spots from thousands of receivers worldwide. But global data is noisy—a pileup in Europe doesn't affect your chances calling from North America.

QSO Predictor filters spots by **geographic proximity to the target**:

| Tier | Source | Weight | Why It Matters |
|------|--------|--------|----------------|
| **Tier 1** | Target station directly | 100% | If they upload, this IS their receiver |
| **Tier 2** | Same 4-char grid square | 90% | ~100km radius, very similar propagation |
| **Tier 3** | Same 2-char field | 60% | ~1000km radius, regional approximation |
| **Tier 4** | Global | 20% | Background context only |

**Why this works:** Propagation is regional. A station 100km from your target experiences nearly identical conditions. A station 5000km away does not.

### Signal Density Scoring

WSJT-X's decoder can reliably decode 2-3 overlapping signals via signal subtraction (per K1JT's research). The algorithm uses this:

```python
density_score(count):
    if count <= 3: return 90 + (3 - count) * 3  # 93-99
    if count <= 5: return 70 - (count - 3) * 10  # 50-70
    if count > 5:  return max(10, 50 - (count - 5) * 10)  # 10-40
```

**Proven frequencies** (where target IS decoding) with 1-3 signals score highest. Empty gaps are "unproven"—they could be clear, or could have local QRM you can't see.

### Frequency Recommendation Algorithm

The score at each frequency combines:

1. **Density score** from tier 1 data (if available)
2. **Gap bonus** for clear areas
3. **Edge penalty** for band edges
4. **Collision penalty** for overlapping your target's TX
5. **Sweep tilt** (v2.8.1) — when the live pattern tracker sees the target working its pileup methodically toward one end of the passband, the whole curve is tilted up to ±8% toward the end the target reaches first. A weight, not an override: a proven-ideal 100 at the "wrong" end still beats a regionally-quiet 82 at the favored end.

**Sticky behavior:** The recommendation only moves when:
- Current spot's score drops significantly (congestion)
- A substantially better option appears (>15 point improvement)

This prevents the green line from bouncing around.

---

## Part 2: Local Intelligence System

### The Insight

While target perspective tells you about the RF environment, it doesn't tell you **how the operator behaves**. Two stations in identical pileups might:

- Station A: Always picks the loudest signal
- Station B: Works methodically low-to-high
- Station C: Picks randomly for "fairness"

Your strategy should differ for each. Local Intelligence learns these patterns.

### Data Sources

**ALL.TXT Logs:**
Your WSJT-X/JTDX automatically logs every decode. This is a goldmine:

- Every CQ call from every station
- Every answer they sent
- Signal reports for all callers
- Timestamps for session analysis

**What we extract:**
- Who called CQ
- Who they answered
- What SNR the answered station had
- What other callers were in the pileup at that moment
- Whether QSOs completed (73/RR73)

### Behavioral Classification

**Picking Behavior:**

For each observed QSO, we calculate:

```python
was_loudest = (answered_snr >= max_pileup_snr - 1dB)
```

After multiple observations:
- **Loudest First:** >70% pick the loudest caller
- **Methodical:** 30-70% loudest picks (may sweep by frequency)

**Sweep direction** (live sessions): the tracker also computes a rank correlation between the *order* in which the target answered its last ten callers and the *frequency* each caller was on. |ρ| > 0.5 classifies the target as **Methodical High → Low** or **Low → High**, and that direction feeds the band map's sweep tilt (Part 6). The correlation is pure stdlib since v2.8.1 — it used to depend on scipy, which the packaged builds don't include, so no exe/DMG ever detected a sweep.
- **Random/Fair:** <30% loudest picks

**Confidence** scales with observation count:

```python
confidence = base_confidence * min(1.0, observations / 10)
```

### Persona System

When we don't have direct picking observations, we classify by **activity traits**:

**Observable traits:**
```python
qso_rate = total_qsos / total_session_minutes
completion_rate = completed_qsos / total_qsos
cq_to_qso_ratio = total_cqs / total_qsos
avg_session_minutes = total_session_seconds / (sessions_seen * 60)
```

**Persona definitions:**

| Persona | QSO Rate | Completion | Behavior |
|---------|----------|------------|----------|
| **Contest Op** | >2.0/min | >70% | Loudest first (75%) |
| **Auto-Seq Runner** | 1.0-2.5/min | >80% | Methodical (40%), Mixed |
| **DX Hunter** | any | <50% | Random (40%), Loudest (40%) |
| **Casual Op** | <1.0/min | >75% | Methodical (50%) |
| **Big Gun** | >1.5/min | any, CQ ratio >1.5 | Loudest (65%) |

**Matching algorithm:**
```python
def matches(record, persona):
    for each threshold in persona:
        if record violates threshold:
            return False
    return True, score  # score = fraction of constraints satisfied
```

### Prediction Hierarchy

When predicting behavior for a station:

1. **Session cache** — Live updates from current session (highest priority)
2. **Historical record** — Direct picking observations from logs (if observations ≥ 3)
3. **Persona match** — Activity traits match a persona (if no picking data)
4. **Prefix aggregate** — Average behavior of similar callsigns (fallback)
5. **Default** — "Observing..." with neutral priors

### Session Tracking

**Real-time analysis** of the current session:

```python
SESSION_GAP = 300 seconds  # 5 minutes = new session

For each decode:
    if target CQs:
        reset pileup tracking
    if someone calls target:
        add to current pileup with SNR
    if target answers someone:
        record: who answered, was_loudest, pileup_size
        update Bayesian belief
```

**Bayesian updating:**
```python
prior = get_prior(callsign)  # From history or persona
likelihood = P(observation | style)
posterior = normalize(prior * likelihood)
```

Beliefs converge after 5-10 observations per session.

### Session Boundary Detection

Detecting when a station starts/stops operating:

```python
if (current_timestamp - last_activity) > 5 minutes:
    close_session()
    start_new_session()
```

This allows tracking:
- Session count (marathon vs. quick hit operators)
- Session duration
- Cross-session behavior consistency

---

## Part 3: Path Status

### How Path Detection Works

Your logging program reports your TX to PSK Reporter. We query:

1. **Has target decoded you?** → CONNECTED
2. **Has anyone in target's grid decoded you?** → Path Open
3. **Has anyone in target's field decoded you?** → Path Open (regional)
4. **Reporters exist but none heard you?** → No Path
5. **No reporters in that area?** → Unknown

**Lightweight polling:** Path status updates every 2 seconds using cached data, not per-decode API calls.

### Why Path Matters

**CONNECTED** is the strongest signal—the target has literally decoded your callsign. You're in their receiver. Call immediately.

**Path Open** means propagation exists to that region, even if the specific target hasn't heard you. Good odds.

**No Path** is concerning—reporters exist but your signal isn't reaching them. Consider:
- Wait for propagation improvement
- Increase power if possible
- Try different frequency
- Move on to other targets

---

## Part 4: MQTT Data Engine

### Why MQTT Instead of HTTP

PSK Reporter's HTTP API has rate limits and polling delays. MQTT provides:

- **Real-time streaming:** Spots arrive within seconds
- **No rate limits:** Continuous flow, no bans
- **Filtered subscription:** Only receive spots for our bands/modes

### Connection Architecture

```
Subscribe to: pskr/filter/v2/{band}/{mode}/#

Message format: JSON with:
- receiverCallsign, receiverGrid
- senderCallsign, senderGrid
- frequency, snr, mode
- timestamp
```

**Retention:** Spots older than 15 minutes are discarded (propagation changes).

### Fallback Handling

If MQTT disconnects:
- Automatic reconnection with exponential backoff
- Local Intelligence continues working (doesn't need MQTT)
- UI shows connection status

---

## Part 5: Propagation Prediction (IONIS)

### Why Add a Propagation Model?

PSK Reporter tells you what signals *are* reaching the target's region right now. That's empirical and immediate — but it has two gaps:

1. **No data gap:** if no reporters near the target are currently active on your band, PSK Reporter tells you nothing. The path might be wide open or bone dead.
2. **Forward-looking gap:** PSK Reporter is retrospective. It can't tell you whether conditions are improving or degrading over the next 30 minutes.

IONIS is a compact propagation model bundled with QSO Predictor that fills these gaps with a physics-based prediction.

### Prediction Tiers

Rather than a confidence percentage (which invites false precision), IONIS outputs a discrete tier:

| Tier | Meaning |
|------|---------|
| **STRONG** | Path is wide open; propagation is not the limiter |
| **OPEN** | Usable path; moderate conditions |
| **MARGINAL** | Weak path; requires good operating and some luck |
| **CLOSED** | Model predicts the path is not viable |

These tiers are meant as a directional input to your decision-making, not a guarantee.

### Implementation

IONIS is a small neural-network-derived inference engine packaged in the `ionis/` subdirectory. Key characteristics:

- **Pure numpy inference.** No PyTorch dependency — weights run through a numpy-native forward pass, keeping the QSOP distribution lean.
- **805KB weights** bundled with the application; no network fetch required at prediction time.
- **Three-module structure:**
  - `engine.py` — the inference loop
  - `features.py` — feature extraction from time, geography, and solar conditions
  - `physics_override.py` — rule-based overrides for cases where the model's output would contradict basic physics (e.g., band clearly dead for geometric reasons)

### Vs-Reality Comparison

IONIS predictions are compared live against PSK Reporter spots from your own geographic field (e.g. a North American operator uses spots from the FN field to assess whether the model's prediction aligns with observation).

When the model says OPEN but no one in your field is decoding the target, that's a signal to trust reality over the model. When the model says CLOSED but spots are flowing, reality wins there too.

This comparison is the honest version of propagation prediction: use the model as one input, defer to empirical data when they disagree.

### Data Sources for Inputs

IONIS derives its input features from:
- **Current UTC time** and computed solar position
- **NOAA solar API** for current flux, Kp, and related indices
- **Target grid** from UDP Status messages (WSJT-X/JTDX) or PSK Reporter MQTT spots
- **Your grid and band** from QSOP configuration

The widget shows "Awaiting target grid…" when no source has provided a grid yet, and hides entirely on target clear.

---

## Part 6: Scoring Engine

### What the Engine Does

The scoring engine evaluates every 60 Hz bucket across the FT8/FT4 passband (nominally 300–2700 Hz) and produces a score 0–100 for each. The score drives the visible score graph and determines the green recommendation line.

### Core Insight: Silence Is Evidence

In FT8, each receiver decodes the full passband simultaneously. A PSK Reporter uploader that is currently submitting spots on any frequency is, by definition, actively monitoring the whole band.

This means: **if an active uploader is silent about a given 60 Hz bucket, that silence is evidence of absence of signal**, not missing data. One reporter's silence is one sample. Multiple reporters' silence is consensus that the slot is clear.

This reframing — reporter count as spatial stability of the observation — is the foundation of how the engine evaluates quiet slots.

### Scoring Inputs

For each 60 Hz bucket, the engine considers:

1. **Proven Tier 1 activity** — signals actually decoded by the target (cyan on the band map)
2. **Regional Tier 2/3 activity** — signals decoded by stations geographically near the target
3. **Reporter count** — how many distinct PSK Reporter uploaders are currently active in the target's region
4. **Band edge distance** — how close to 300 Hz or 2700 Hz (edge penalty)
5. **Local busy state** — whether your own radio is currently hearing strong signal at this frequency
6. **Target TX frequency** — penalty for collision with the target's own transmit slot

### Continuous Confidence Curve

Quiet slots are scored with a continuous confidence curve rather than a hard gate:

```
score = 50 + min(1.0, reporters / 6) × 32
```

This produces a range of 50–82 for quiet slots, scaled by how many reporters are attesting to the silence. Six or more reporters saturates the curve at 82.

The previous design used a hard reporter-count threshold; this version is smoother and better represents the underlying confidence.

### Plateau Tie-Break (v2.8.1)

Every quiet slot in a region gets the *same* score from the curve above, so with no Tier 1 data the whole passband is a flat plateau and `argmax` returned its first index — the recommendation sat at ~300 Hz whenever the target had no direct spots (the OH0ERF 1087 Hz pick). Two small continuous terms, capped well below the sweep tilt so they only decide ties, now break the plateau: up to +2 for *clearance* (distance to the nearest busy or congested index — the middle of a quiet stretch beats a slot hugging a signal) and up to −1 for distance from the passband centre.

### Sweep-Aware Tilt (v2.8.1)

When the session tracker reports a methodical sweep with confidence ≥ 0.55, the score map is multiplied by `1 + direction × confidence × 0.08 × position`, where `position` runs −1 at 200 Hz to +1 at 2800 Hz, then clamped back to 0–100. The tilt applies to candidate ordering, the hysteresis comparison, the regional argmax and the gap fallback alike, and clears on target change.

### Suspicious Gap Dampening

When a quiet slot is flanked on both sides by heavy Tier 1 activity, the engine dampens its score (up to 30%). Reasoning: if multiple signals are present just below and just above a frequency, and the target is decoding them, then the silence *in* that slot is much more likely to be local QRM at the reporter's end (or the reporter's radio bandwidth clipping) rather than a genuinely clear frequency at the target.

This mostly catches cases where band-map reporters have anti-pileup filtering or narrow-band receivers that punch holes in their apparent coverage.

### Proven-Activity Override

Tier 1 proven scores override the `local_busy` gate. Rationale: FT8 transmit and receive alternate in 15-second cycles. A signal that's loud at your location during the *receive* cycle does not block *your* transmit at the same frequency during the *transmit* cycle. If the target has a history of decoding a given frequency (Tier 1 evidence), that's stronger signal than your local receiver noise.

### Score Reasoning Tooltips

Each 60 Hz bucket carries a compact `score_reason` enum (stored as int8 for memory efficiency) plus a context dict capturing the specific factors that drove the score. Hovering over the score section reveals why each slot scored the way it did — essential for understanding why the green line is where it is, and for debugging surprising recommendations.

### Perspective Query Window

The engine queries a 180-second window of perspective spots (extended from an earlier 60-second window). This bridges the gaps between PSK Reporter's batched upload intervals — without it, cyan bars could visually vanish between batches even though the underlying reality hadn't changed.

The band map's visual decay is matched to this window for consistency.

---

## Part 7: Outcome Recording

### Why Record Outcomes?

QSOP makes real-time recommendations. Over time, those recommendations should be evaluated — did the strategy that scored 85 actually produce more responses than the strategy that scored 45? The only way to know is to log outcomes and compare.

OutcomeRecorder is the data collection layer. It runs in the background during normal operation, emitting a JSONL event whenever a tracked call with a target reaches a terminal state.

### Outcome Tiers

| Outcome | Meaning |
|---------|---------|
| **NO_RESPONSE** | Target was called, target did not respond |
| **RESPONDED** | Target decoded your callsign (via `on_decode`), regardless of whether a full QSO was completed |
| **QSO_LOGGED** | Full QSO completed and logged by WSJT-X/JTDX |

Each outcome captures a snapshot of the state *at the moment the outcome fired* — including score, tier, density, competition, and IONIS tier. Crucially, the snapshot is taken **before** `clear_target()` resets state, ensuring the recorded data reflects what QSOP actually recommended.

### Event Format

Outcomes write to `outcome_history.jsonl` as one JSON object per line:

- Compact: one small JSON object per attempt
- Append-only: no in-place updates, which means safe against truncation or concurrent access
- Terminal events only: nothing is written until the attempt reaches a terminal state — no per-tick heartbeats

**Schema v2 (v2.5.8):** each event now also embeds the tactical picture at the moment the target was selected — competition, pileup rank, SNR margins, behavior-model state, predicted success probability, and strategy recommendation — plus a compact per-TX-cycle trace of how the attempt unfolded. This is groundwork for planned self-evaluation and personalized-recommendation analysis in a future release. v1 events remain readable, and mixed v1/v2 files are handled fine. The file stays machine-local (`~/.qso-predictor/outcome_history.jsonl`) and is never uploaded.

### Analysis is Deferred

The recorder only collects. Analysis happens on demand — the user can trigger a self-evaluation pass at any point and compare recommendation patterns against outcomes.

Deliberately, this is not wired into any always-on dashboard. The recorder is quiet, the analysis is opt-in, and the raw data sits as a simple JSONL file the user can inspect, export, or feed to external tools.

---

## Part 8: QSO Logged Detection

### How It Works

When JTDX/WSJT-X logs a QSO, it sends a UDP message (Type 5) containing:
- Logged callsign
- Grid square
- Timestamp
- Mode and reports

QSO Predictor listens for this message and can automatically clear the target.

### Technical Details

The QSO Logged message format varies between WSJT-X and JTDX versions. QSO Predictor uses a smart parser that:
- Tries multiple QDateTime format sizes (12-17 bytes)
- Validates extracted callsign looks legitimate
- Handles both WSJT-X and JTDX implementations

### Auto-Clear Logic

```python
on_qso_logged(logged_call):
    if auto_clear_enabled:
        if logged_call == current_target:
            clear_target()
```

This ensures you only clear when you've actually logged the station you were targeting.

---

## Part 9: Architecture Overview

```
┌───────────────────────────────────────────────────────────────────┐
│                        QSO Predictor                              │
├───────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐    │
│  │  MQTT       │  │  UDP        │  │  Log Parser             │    │
│  │  (PSK Rptr) │  │  (WSJT-X)   │  │  (ALL.TXT)              │    │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────────┘    │
│         │                │                     │                  │
│         ▼                ▼                     ▼                  │
│  ┌───────────────────────────────────────────────────────────────┐│
│  │              Perspective Analyzer                             ││
│  │  - Geographic tiering (T1/T2/T3/T4)                           ││
│  │  - Rolling 180s window                                        ││
│  │  - Reporter count aggregation                                 ││
│  └──────────────────────┬────────────────────────────────────────┘│
│                         │                                         │
│  ┌──────────────────────┴────────────────────────────────────────┐│
│  │              Session Tracker                                  ││
│  │  - Pileup tracking / live behavior analysis                   ││
│  │  - Pattern detection                                          ││
│  └──────────────────────┬────────────────────────────────────────┘│
│                         │                                         │
│  ┌──────────────────────┴────────────────────────────────────────┐│
│  │              Behavior Predictor                               ││
│  │  - Historical records / Persona matching                      ││
│  │  - Bayesian inference                                         ││
│  └──────────────────────┬────────────────────────────────────────┘│
│                         │                                         │
│         ┌───────────────┼───────────────┐                         │
│         ▼               ▼               ▼                         │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────┐           │
│  │ Scoring    │  │ IONIS      │  │ Insights Panel     │           │
│  │ Engine     │  │ Engine     │  │ - Pileup / Strategy│           │
│  │ (band map) │  │ (propag.)  │  │ - Success prob.    │           │
│  └────────────┘  └────────────┘  └────────────────────┘           │
│         │                                                         │
│         ▼                                                         │
│  ┌────────────────────────────────────────────────────────────────┐│
│  │              OutcomeRecorder                                   ││
│  │  - Captures terminal-event snapshots to JSONL                  ││
│  │  - NO_RESPONSE / RESPONDED / QSO_LOGGED                        ││
│  └────────────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────────┘
```

### Alternative Ingest: FT8web

The UDP (WSJT-X) box above is one of two possible decode sources. QSOP can instead ingest decodes, status updates, and QSO-logged events from [FT8web](https://ft8web.ok1cdj.com/), OK1CDJ's browser-based FT8/FT4 client, over a local WebSocket (Settings → Network). The stream uses FT8web's External Data Stream feature, which the QSO Predictor project contributed upstream.

Two design points keep the rest of the pipeline source-agnostic:

1. **Same slots.** The FT8web handler emits the same decode / status / QSO-logged signals as the UDP handler, so the analyzer, session tracker, scoring engine, and OutcomeRecorder neither know nor care which source is feeding them.
2. **UDP re-broadcast.** A browser can't send UDP, so the handler re-encodes every FT8web message as a standard WSJT-X-format UDP datagram and sends it to the configured forward ports. Downstream consumers (GridTracker, JTAlert, loggers) keep working unchanged.

QSOP expects one active source at a time. While an FT8web client is connected, the "No data from WSJT-X" health warning is suppressed (UDP silence is expected then); if both sources feed simultaneously, the health monitor raises a "Two data sources active" warning rather than trying to merge two conflicting dial-frequency/status streams.

---

## Performance Considerations

### Bootstrap Speed

**Challenge:** Parse millions of decodes in seconds

**Solution:**
- Time-limited scanning (30 second timeout)
- Recent data priority (newest files first)
- Early termination (stop when enough data collected)
- Simplified parsing (skip irrelevant fields)

**Typical performance:** 500K decodes in 10-15 seconds

### Memory Usage

- **Behavior history:** ~1KB per station
- **Session cache:** ~100 bytes per active station
- **Perspective data:** ~50KB per target (rolling window)

Total: ~50-100MB typical operation

### Real-Time Updates

- **Target change latency:** <100ms to show loading state
- **Lookup latency:** 1-3 seconds for log search
- **Prediction update:** <50ms after new observation

---

**73 de WU2C**
