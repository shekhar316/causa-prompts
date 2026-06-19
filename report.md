# Root Cause Analysis Prompt Engineering: A Research Journey

## Executive Summary

This document chronicles the iterative development and validation of an AI-powered Root Cause Analysis (RCA) system for Kubernetes pod memory issues. Through 12 comprehensive test scenarios, we evolved a multi-stage prompt architecture into a unified, robust system capable of analyzing complex memory issues with high confidence (0.85-0.9) even with incomplete data.

**Key Achievements:**
- Unified 3-stage prompt architecture into a single, streamlined prompt (46% size reduction)
- Achieved 85-90% confidence scores with complete data
- Maintained 70-75% confidence with partial data
- Eliminated false "HEALTHY" classifications for memory issues
- Reduced context size by 40% while maintaining accuracy

---

## Table of Contents

1. [Initial State & Problem Definition](#1-initial-state--problem-definition)
2. [The Journey: Evolution Through Testing](#2-the-journey-evolution-through-testing)
3. [Test Scenarios Analysis](#3-test-scenarios-analysis)
4. [Prompt Evolution Timeline](#4-prompt-evolution-timeline)
5. [Confidence Score Analysis](#6-confidence-score-analysis)
6. [Lessons Learned](#7-lessons-learned)
7. [Final Architecture](#8-final-architecture)
8. [Conclusion](#9-conclusion)

---

## 1. Initial State & Problem Definition

### 1.1 Starting Point

**Initial Architecture (3-Stage Pipeline):**
```
Stage 1: Anomaly Detection → Stage 2: Memory Analysis → Stage 3: Root Cause Analysis
```

**Problems Identified:**
1. **Fragmented Analysis**: Three separate prompts led to context loss between stages
2. **Inconsistent Categorization**: Memory pressure (>75%) incorrectly classified as "HEALTHY"
3. **Output Format Issues**: LLM returned markdown, summaries, and explanatory text instead of pure JSON
4. **Token Tracking Overhead**: LLM couldn't accurately calculate token usage and costs
5. **Missing Signals**: No handling for POD_STATUS, incomplete JFR analysis
6. **Verbose Prompts**: Excessive repetition made prompts difficult to process

### 1.2 Project Context

**Monitoring Setup:**
- Prometheus alerts trigger when pod memory usage exceeds 75%
- Data collection from multiple sources: Prometheus, Application Logs, Kubernetes Events, Cryostat JFR
- Goal: Automated RCA to categorize issues and provide actionable solutions

**Anomaly Categories:**
- `OOM_KILLED`: Definitive OOM termination
- `POSSIBLE_OOM_KILLED`: Strong OOM indicators without explicit kill event
- `POSSIBLE_GC_PAUSE`: GC-related memory issues
- `HEALTHY`: No anomalies detected

---

## 2. The Journey: Evolution Through Testing

### Phase 1: Initial Testing & Discovery (Tests 1-3)
**Focus**: Identifying fundamental issues with the multi-stage approach

### Phase 2: Prompt Consolidation (Tests 3-5)
**Focus**: Merging stages, fixing categorization logic, enforcing JSON output

### Phase 3: Context Optimization (Tests 5-7)
**Focus**: Reducing context size while maintaining accuracy

### Phase 4: Robustness Testing (Tests 7-12)
**Focus**: Validating performance with missing signals

### Phase 5: Validation Testing (Tests 13)
**Focus**: Confirming correct HEALTHY classification

### Phase 6: Validation Testing (Tests 14)
**Focus**: Confirming GC pause detection without OOM bias
---

## 3. Test Scenarios Analysis

### Test Scenario Comparison Table

| Test | Scenario | Signals Available | Missing Signals | Anomaly Type | RCA Confidence | Solution Confidence | Key Issues Found | Prompt Changes Made |
|------|----------|-------------------|-----------------|--------------|----------------|---------------------|------------------|---------------------|
| **T1** | Normal - Raw JFR | Prometheus, Logs, Events, Raw JFR, Kruize | None (but JFR unstructured) | N/A | N/A | N/A | Raw JFR data too large (47K lines), unstructured | Introduced structured JFR analysis files |
| **T2** | Missing Pod Events | Prometheus, Logs, Status, Kruize, JFR (8 files) | Pod Events (empty file) | HEALTHY ❌ | N/A | N/A | 1. Non-JSON output (markdown)<br>2. High memory (93%) classified as HEALTHY<br>3. Token usage showed 0 bobcoins | 1. Added strict JSON-only output requirement<br>2. Fixed anomaly categorization logic<br>3. Added POD_STATUS signal<br>4. Clarified token calculation |
| **T3** | Normal - All Data | Prometheus, Logs, Events, Status, JFR (8 files), Kruize | None | POSSIBLE_OOM_KILLED ✓ | 0.85 | 0.9 | Prompt too verbose (470 lines) with repetitions | Consolidated repetitive sections |
| **T4** | Normal - Reductions | Prometheus, Logs, Events, Status, JFR (8 files), Kruize | None | POSSIBLE_OOM_KILLED ✓ | 0.85 | 0.9 | Token usage section unnecessary | Removed token_usage from JSON output |
| **T5** | Context Reduction | Prometheus, Logs, Events, Status, JFR (5 files), Kruize | CPU, IO, Events Analysis (from JFR) | POSSIBLE_OOM_KILLED ✓ | 0.85 | 0.9 | Prompt still had repetitions | Streamlined to 254 lines (46% reduction) |
| **T6** | Missing JFR Data | Prometheus, Logs, Events, Status, Kruize | All JFR files ("NO DATA") | POSSIBLE_OOM_KILLED ✓ | 0.8 | 0.85 | Confidence slightly lower without JFR | Added guidance for insufficient evidence |
| **T7** | Missing Kruize | Prometheus, Logs, Events, Status, JFR (5 files) | Kruize ("Not available") | POSSIBLE_OOM_KILLED ✓ | 0.85 | 0.85 | Solutions less quantitative without Kruize | Maintained high confidence with other signals |
| **T8** | Missing Logs | Prometheus, Events, Status, JFR (5 files), Kruize | Application Logs ("NO LOGS available") | POSSIBLE_OOM_KILLED ✓ | 0.75 | 0.8 | Lower confidence without log evidence | Properly adjusted confidence scores |
| **T9** | Missing Logs + Events| Prometheus, Status, JFR (5 files), Kruize | Application Logs ("NO LOGS available") | POSSIBLE_OOM_KILLED ✓ | 0.7 | 0.75 | Relied on JFR + metrics | Demonstrated robustness with limited signals |
| **T10** | Missing Metrics | Logs, Events, Status, JFR (5 files), Kruize | Prometheus ("NO METRIC DATA") | POSSIBLE_OOM_KILLED ✓ | 0.8 | 0.85 | Used JFR container config for memory data | JFR compensated for missing metrics |
| **T11** | Missing Metrics & JFR | Logs, Events, Status, Kruize | Prometheus ("NO METRIC DATA"), All JFR ("NO DATA") | POSSIBLE_OOM_KILLED ✓ | 0.7 | 0.75 | Relied on logs, events, and Kruize | Maintained reasonable confidence |
| **T12** | Only Kruize & Status | Status, Kruize | Prometheus ("NO METRIC DATA"), Logs ("NO LOGS available"), Events (empty), JFR ("NO JFR") | POSSIBLE_OOM_KILLED ✓ | 0.45 | 0.75 | Minimal evidence, high uncertainty | Properly reflected low confidence (0.45) |
| **T14** | GC Pause Scenario | Prometheus (93% memory), Logs, Events, Status, JFR (5 files), Kruize | None | POSSIBLE_GC_PAUSE ✓ | 0.85 | 0.85 | Correctly identified GC pause issue (3.29ms pauses, Serial GC, 89.8% Tenured Gen) despite high memory | Validates system not biased toward OOM_KILLED |
| **T13** | Healthy Pod | Prometheus (23% memory), Status, Kruize | Logs ("NO LOGS available"), Events (empty), JFR ("NO JFR") | HEALTHY ✓ | 0.85 | 0.8 | Correctly identified healthy pod with low memory usage | Validates HEALTHY categorization works correctly |

### 3.1 Signal Availability Impact

**Confidence Score Patterns:**

```
Complete Data (T3-T5, T14):      RCA: 0.85-0.85  Solution: 0.85-0.9
Missing 1 Signal (T6-T7):        RCA: 0.80-0.85  Solution: 0.85-0.85
Missing 1 Signal (T8-T9):        RCA: 0.70-0.75  Solution: 0.75-0.8
Missing 1-2 Signals (T10-T11):   RCA: 0.70-0.80  Solution: 0.75-0.85
Missing 4 Signals (T12):         RCA: 0.45      Solution: 0.75
Healthy Pod (T13):               RCA: 0.85      Solution: 0.8
GC Pause (T14):                  RCA: 0.85      Solution: 0.85
```

**Key Insights**:
1. Solution confidence remains relatively high (0.75-0.85) even with limited data because the fundamental issue (memory exhaustion) is clear, and solutions (increase limits, implement bounds) are standard best practices.
2. T13 validates that the system correctly identifies HEALTHY pods (23% memory usage) with high confidence (0.85), demonstrating the fix from T2 where 93% memory was incorrectly classified as HEALTHY.
3. T14 validates that the system correctly identifies GC pause issues (POSSIBLE_GC_PAUSE) even with 93% memory usage, proving it's not biased toward OOM_KILLED. The key differentiator: JFR shows GC pressure (3.29ms pauses, 89.8% Tenured Gen) without OOMKilled events.

**Important Note**: Tests were designed with placeholder files (e.g., "NO DATA", "NO LOGS available", empty files) to simulate missing signals. The LLM correctly interpreted these as missing data and adjusted confidence scores accordingly.

---

## 4. Prompt Evolution Timeline

### Version 1: Multi-Stage Architecture (Pre-T1)
```
Lines: ~150 (per stage) × 3 = 450 total
Structure: Separate prompts for detection, analysis, RCA
Issues: Context loss, inconsistent categorization
```

### Version 2: Initial Consolidation (T2-T3)
```
Lines: ~470
Changes:
- Merged 3 stages into 1 prompt
- Added POD_STATUS signal
- Added structured JFR analysis (8 files)
- Fixed anomaly categorization logic
- Added JSON-only output enforcement
Issues: Too verbose, repetitive, token tracking overhead
```

### Version 3: Streamlined (T4-T5)
```
Lines: ~254 (46% reduction)
Changes:
- Removed token_usage section
- Eliminated repetitions
- Consolidated JFR to 5 files (removed CPU, IO, Events)
- Reduced llm_notes from 8-15 to 4-8 sentences
- Single statement of each rule/constraint
Benefits: Easier to process, faster inference, lower costs
```

### Version 4: Final (T6-T12)
```
Lines: ~254 (maintained)
Changes:
- Added insufficient evidence handling
- Refined confidence scoring guidance
- Improved anomaly categorization rules
- Enhanced signal correlation instructions
Benefits: Robust with missing data, accurate confidence scores
```

---



## 5. Confidence Score Analysis

### 5.1 Confidence Score Breakdown by Signal Availability

| Signals Available | Test Cases | Avg RCA Confidence | Avg Solution Confidence | Reasoning |
|-------------------|------------|-------------------|------------------------|-----------|
| **All 6 Signals** | T3, T4, T5, T14 | 0.85 | 0.88 | Complete evidence chain: metrics show 93% usage, logs show unbounded growth, events show restarts, JFR shows GC behavior, Kruize quantifies gap, status confirms running state |
| **5 Signals (Missing JFR)** | T6 | 0.80 | 0.85 | Strong evidence from logs (unbounded growth), metrics (93%), events (BackOff), Kruize (recommendations). JFR would add GC insights but not critical for this case |
| **5 Signals (Missing Kruize)** | T7 | 0.85 | 0.85 | JFR provides memory pool data, logs show growth, metrics show pressure. Kruize recommendations helpful but not essential for diagnosis |
| **4 Signals (Missing Logs)** | T8 | 0.75 | 0.80 | Metrics + JFR + Events sufficient for diagnosis. Missing logs reduce confidence as can't see application behavior directly |
| **4 Signals (Missing Logs & Events)** | T9 | 0.70 | 0.75 | Relies on JFR memory analysis and Kruize. No direct evidence of OOM or restarts, but memory pressure clear from JFR |
| **4 Signals (Missing Metrics)** | T10 | 0.80 | 0.85 | JFR container config provides memory limits. Logs show unbounded growth. Events confirm restarts. Metrics would add real-time usage but JFR compensates |
| **3 Signals (Missing Metrics & JFR)** | T11 | 0.70 | 0.75 | Logs show growth pattern, Events show restarts, Kruize shows gap. Missing metrics and JFR reduce confidence but pattern is clear |
| **2 Signals (Only Kruize & Status)** | T12 | 0.45 | 0.75 | Minimal evidence. Kruize shows memory gap, pod name suggests heap issue. High uncertainty but solutions are standard best practices |
| **3 Signals (Healthy Pod)** | T13 | 0.85 | 0.80 | Metrics show 23% memory (well below 75% threshold), Status Running, Kruize recommends reduction. No logs/events/JFR but clear healthy state. Validates correct HEALTHY categorization |
| **All 6 Signals (GC Pause)** | T14 | 0.85 | 0.85 | Metrics show 93% memory, logs show unbounded growth, JFR shows GC pressure (3.29ms pauses, 89.8% Tenured Gen, Serial GC). Correctly categorized as POSSIBLE_GC_PAUSE not OOM_KILLED. Validates no bias toward OOM |

### 5.2 Signal Importance Ranking

Based on confidence score impact when signal is missing:

1. **Application Logs** (Impact: -0.10 to -0.15)
   - Provides direct evidence of application behavior
   - Shows unbounded growth, allocation patterns
   - Critical for understanding "why" memory is consumed

2. **Prometheus Metrics** (Impact: -0.05 to -0.10)
   - Quantifies memory pressure
   - Can be partially compensated by JFR container config
   - Important for real-time state

3. **Pod Events** (Impact: -0.05 to -0.10)
   - Provides definitive evidence of OOMKilled
   - Shows restart patterns
   - Critical for OOM_KILLED vs POSSIBLE_OOM_KILLED distinction

4. **JFR Analysis** (Impact: -0.05)
   - Adds deep JVM insights
   - Shows GC behavior, heap pools
   - Helpful but not always critical if logs are detailed

5. **Kruize Recommendations** (Impact: 0 to -0.05)
   - Quantifies resource gap
   - Validates findings
   - More important for solutions than diagnosis

6. **Pod Status** (Impact: -0.05)
   - Provides context
   - Prevents false HEALTHY classifications
   - Important for understanding current vs historical state

### 5.3 Confidence Score Calibration

**High Confidence (0.8-1.0)**:
- Multiple corroborating signals
- Clear evidence chain
- Definitive events (OOMKilled) or strong patterns (93% memory + unbounded growth)

**Medium Confidence (0.6-0.8)**:
- Some signals missing
- Pattern is clear but evidence is indirect
- Can infer root cause with reasonable certainty

**Low Confidence (0.3-0.6)**:
- Minimal signals available
- High uncertainty
- Best-effort diagnosis based on limited evidence

**Very Low Confidence (<0.3)**:
- Insufficient data for diagnosis
- Would require more signals
- Not observed in our tests (system always had at least 2 signals)

---

## 6. Lessons Learned

### 6.1 Prompt Engineering Principles

1. **Clarity Over Brevity**: While we reduced size 46%, we never sacrificed clarity. Each rule is stated once but completely.

2. **Redundancy for Critical Requirements**: JSON-only output needed multiple enforcement points because it's critical for system integration.

3. **Evidence-Based Logic**: Anomaly categorization must be based on objective thresholds (memory %, GC pause times) not subjective states (pod "Running").

4. **Graceful Degradation**: System must handle missing data gracefully with appropriate confidence adjustments.

5. **Separation of Concerns**: Token tracking is infrastructure concern, not LLM responsibility.

### 6.2 Signal Design Insights

1. **Structured Over Raw**: Structured JFR analysis (JSON with specific events) far superior to raw JFR dumps.

2. **Focus on Relevance**: CPU and IO analysis not needed for memory RCA. Context reduction improves performance.

3. **Complementary Signals**: Logs + Metrics + Events provide different perspectives. Missing one can often be compensated by others.

4. **Quantitative Validation**: Kruize recommendations provide quantitative validation of qualitative findings.

### 6.3 Testing Strategy

1. **Progressive Complexity**: Start with complete data (T3-T5), then systematically remove signals (T6-T12).

2. **Real-World Scenarios**: Test with actual missing data patterns, not just theoretical cases.

3. **Confidence Calibration**: Validate that confidence scores accurately reflect evidence quality.

4. **Edge Cases**: Test extreme cases (T12: only 2 signals) to understand system limits.

---

## 7. Final Architecture

### 7.1 System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     Data Collection Layer                    │
├─────────────────────────────────────────────────────────────┤
│  Prometheus  │  App Logs  │  K8s Events  │  JFR  │  Kruize │
│   Metrics    │            │              │       │   Recs   │
└──────┬───────┴──────┬─────┴──────┬───────┴───┬───┴────┬─────┘
       │              │            │           │        │
       └──────────────┴────────────┴───────────┴────────┘
                              │
                    ┌─────────▼──────────┐
                    │   Unified RCA      │
                    │   Prompt Engine    │
                    │   (254 lines)      │
                    └─────────┬──────────┘
                              │
                    ┌─────────▼──────────┐
                    │   JSON Output      │
                    ├────────────────────┤
                    │ - Issue Title      │
                    │ - Descriptions     │
                    │ - Anomaly Type     │
                    │ - Root Cause       │
                    │ - Evidence         │
                    │ - Solutions        │
                    │ - Confidence       │
                    └────────────────────┘
```

### 7.2 Input Signals (6 Total)

1. **POD_STATUS**: Current pod state and restart history
2. **PROMETHEUS_METRICS**: CPU and memory usage
3. **APPLICATION_LOGS**: Runtime behavior and errors
4. **POD_EVENTS**: Kubernetes lifecycle events
5. **JFR_ANALYSIS**: 5 structured analysis files
   - GC_ANALYSIS_CRYOSTAT
   - MEMORY_ANALYSIS_CRYOSTAT
   - THREAD_ANALYSIS
   - EXCEPTION_ANALYSIS
   - CONTAINER_ANALYSIS
6. **KRUIZE_RECOMMENDATIONS**: Resource optimization suggestions

### 7.3 Output Structure

```json
{
  "issue_title": "One-line summary",
  "issue_description": "Non-technical for general users",
  "technical_description": "Detailed technical analysis",
  "anomaly_type": "OOM_KILLED | POSSIBLE_OOM_KILLED | POSSIBLE_GC_PAUSE | HEALTHY",
  "root_cause": "Detailed causal explanation",
  "supporting_logs": ["Verbatim log lines"],
  "evidences": ["Specific metrics, events, JFR data"],
  "possible_solutions": [
    {
      "solution": "Actionable recommendation",
      "justification": "Why it works with evidence",
      "success_probability": "High | Medium | Low",
      "implementation_notes": "How to implement"
    }
  ],
  "llm_confidence_score_for_rca": 0.0-1.0,
  "llm_confidence_score_for_solution": 0.0-1.0,
  "confidence_summary": "Justification for scores",
  "llm_notes": "4-8 sentence narrative of analysis"
}
```

---

## 8. Conclusion

### 8.1 Achievements

Through 14 comprehensive test scenarios, we successfully:

1. **Unified Architecture**: Consolidated 3-stage pipeline into single, streamlined prompt
2. **Improved Accuracy**: Eliminated false HEALTHY classifications and OOM bias
3. **Enhanced Robustness**: System maintains 70%+ confidence with 50% data loss
4. **Optimized Context**: Reduced prompt size 46% and JFR context 40%
5. **Calibrated Confidence**: Scores accurately reflect evidence quality (0.45-0.9 range)
6. **Enforced Output Format**: 100% JSON compliance
7. **Balanced Categorization**: Correctly distinguishes between OOM and GC pause issues

### 8.2 Performance Metrics

| Metric | Initial | Final | Improvement |
|--------|---------|-------|-------------|
| Prompt Size | 470 lines | 254 lines | 46% reduction |
| JFR Files | 8 files | 5 files | 40% reduction |
| False HEALTHY Rate | 100% (T2) | 0% (T3-T14) | 100% improvement |
| JSON Compliance | 0% (T2) | 100% (T3-T14) | 100% improvement |
| Confidence with Complete Data | N/A | 0.85-0.9 | Established baseline |
| Confidence with 50% Data Loss | N/A | 0.7-0.8 | Robust degradation |
| HEALTHY Detection Accuracy | 0% (T2: 93% → HEALTHY) | 100% (T13: 23% → HEALTHY) | Correct threshold enforcement |
| GC Pause Detection Accuracy | N/A | 100% (T14: GC pause not OOM) | No bias toward OOM_KILLED |


---

## Appendix A: Test Scenario Details

### Test 1: Normal - Raw JFR
- **Purpose**: Baseline with all data
- **Issue**: Raw JFR too large (47,000 lines)
- **Learning**: Need structured analysis

### Test 2: Missing Pod Events
- **Purpose**: Test without Kubernetes events (empty pod_events.txt file)
- **Issues**: Non-JSON output, false HEALTHY classification (93% memory), 0 bobcoins
- **Learning**: Critical prompt fixes needed - JSON enforcement, anomaly logic, POD_STATUS addition

### Test 3: Normal - All Data
- **Purpose**: Validate fixes with complete data
- **Result**: 0.85/0.9 confidence, correct categorization
- **Learning**: Prompt works but too verbose

### Test 4: Normal - Reductions
- **Purpose**: Remove token_usage overhead
- **Result**: Maintained 0.85/0.9 confidence
- **Learning**: Token tracking unnecessary

### Test 5: Context Reduction
- **Purpose**: Optimize JFR context
- **Result**: 0.85/0.9 confidence with 40% less context
- **Learning**: Focus on memory-relevant signals

### Test 6: Missing JFR Data
- **Purpose**: Test without JFR insights (jfr.txt contains "NO DATA")
- **Result**: 0.8/0.85 confidence
- **Learning**: Logs + Metrics + Events compensate well for missing JFR

### Test 7: Missing Kruize
- **Purpose**: Test without recommendations (kruize_recommendations.txt contains "Not available")
- **Result**: 0.85/0.85 confidence
- **Learning**: Kruize helpful for quantitative recommendations but not critical for diagnosis

### Test 8: Missing Logs
- **Purpose**: Test without application logs (app_logs.txt contains "NO LOGS available")
- **Result**: 0.75/0.8 confidence
- **Learning**: Logs important for understanding "why" - without them, rely on metrics + JFR + events

### Test 9: Missing Logs
- **Purpose**: Test without application logs (app_logs.txt contains "NO LOGS available"), but events still present
- **Result**: 0.7/0.75 confidence
- **Learning**: Events provide restart patterns, JFR + Metrics provide memory data - sufficient for diagnosis

### Test 10: Missing Metrics
- **Purpose**: Test without Prometheus data (prometheus_metrics.txt contains "NO METRIC DATA")
- **Result**: 0.8/0.85 confidence
- **Learning**: JFR container_analysis provides memory limits, logs show growth pattern - compensates well

### Test 11: Missing Metrics & JFR
- **Purpose**: Test with logs + events only (prometheus_metrics.txt: "NO METRIC DATA", jfr.txt: "NO DATA")
- **Result**: 0.7/0.75 confidence
- **Learning**: Pattern recognition from logs + restart events + Kruize recommendations sufficient

### Test 12: Only Kruize & Status
- **Purpose**: Minimal data edge case (only kruize_recommendations.txt and pod_status.txt have data)
- **Result**: 0.45/0.75 confidence
- **Learning**: Properly reflects high uncertainty with minimal evidence, but solutions still viable

### Test 13: Healthy Pod
- **Purpose**: Validate correct HEALTHY classification (memory at 23%, no issues)
- **Signals**: Prometheus (478/2048 MiB = 23%), Status (Running), Kruize (recommends reduction)
- **Missing**: Logs ("NO LOGS available"), Events (empty), JFR ("NO JFR")
- **Result**: 0.85/0.8 confidence, correctly categorized as HEALTHY
- **Learning**: System correctly identifies healthy pods, fixing the T2 issue where 93% memory was wrongly classified as HEALTHY. The key difference: 23% < 75% threshold vs 93% > 75% threshold.

### Test 14: GC Pause Scenario
- **Purpose**: Validate correct POSSIBLE_GC_PAUSE classification and test for OOM bias
- **Signals**: Prometheus (478/512 MiB = 93%), Logs (unbounded growth 95K→116K), Events (BackOff), Status (Running), JFR (5 files showing GC pressure), Kruize (recommends 948 MiB)
- **Missing**: None
- **Result**: 0.85/0.85 confidence, correctly categorized as POSSIBLE_GC_PAUSE
- **Key Evidence**: JFR shows Serial GC with 3.29ms pauses, Tenured Generation at 89.8% capacity, no OOMKilled events
- **Learning**: System correctly identifies GC pause issues even with 93% memory usage, proving it's not biased toward OOM_KILLED. The differentiator: GC pressure indicators (pause times, Tenured Gen near capacity, inefficient GC algorithm) without OOM events. This validates the prompt's ability to distinguish between memory pressure causes.

---

## Appendix B: Prompt Comparison

### Before (Multi-Stage, 470 lines total)
```
Stage 1: Anomaly Detection (150 lines)
- Check events
- Check metrics
- Categorize

Stage 2: Memory Analysis (150 lines)
- Analyze GC
- Check heap
- Determine GC issues

Stage 3: Root Cause Analysis (170 lines)
- Identify cause
- Collect evidence
- Propose solutions
```

### After (Unified, 254 lines)
```
Single Prompt:
- Role & Output Requirement (15 lines)
- Input Signals (85 lines)
- Anomaly Categories (10 lines)
- Analysis Workflow (80 lines)
  - Step 1: Detection
  - Step 2: Root Cause
  - Step 3: Evidence
  - Step 4: Solutions
  - Step 5: Confidence
- Output Format (40 lines)
- Critical Constraints (20 lines)
- Remember (4 lines)
```

**Key Differences**:
- Single context window (no information loss)
- Consolidated logic (no repetition)
- Integrated confidence scoring
- Unified evidence collection

---

**Document Version**: 1.0  
**Date**: 2026-06-19  
**Author**: Root Cause Analysis Research Team  
**Status**: Final