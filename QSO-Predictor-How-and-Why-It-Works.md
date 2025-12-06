# How and Why It Works

**Technical deep-dive into QSO Predictor's algorithms and architecture**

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

**Sticky behavior:** The recommendation only moves when:
- Current spot's score drops significantly (congestion)
- A substantially better option appears (>15 point improvement)

This prevents the green line from bouncing around.

---

## Part 2: Local Intelligence System (v2.0)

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

## Part 5: QSO Logged Detection (v2.0.3)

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

## Part 6: Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                     QSO Predictor v2.0.3                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐ │
│  │  MQTT       │  │  UDP        │  │  Log Parser             │ │
│  │  (PSK Rptr) │  │  (WSJT-X)   │  │  (ALL.TXT)              │ │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬──────────────┘ │
│         │                │                     │                │
│         ▼                ▼                     ▼                │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │              Session Tracker                                ││
│  │  - Pileup tracking                                          ││
│  │  - Live behavior analysis                                   ││
│  │  - Pattern detection                                        ││
│  └──────────────────────┬──────────────────────────────────────┘│
│                         │                                       │
│  ┌──────────────────────┴──────────────────────────────────────┐│
│  │              Behavior Predictor                             ││
│  │  - Historical records                                       ││
│  │  - Persona matching                                         ││
│  │  - Prefix aggregation                                       ││
│  │  - Bayesian inference                                       ││
│  └──────────────────────┬──────────────────────────────────────┘│
│                         │                                       │
│  ┌──────────────────────┴──────────────────────────────────────┐│
│  │              Insights Panel                                 ││
│  │  - Pileup status                                            ││
│  │  - Behavior display                                         ││
│  │  - Success prediction                                       ││
│  │  - Strategy recommendation                                  ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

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
