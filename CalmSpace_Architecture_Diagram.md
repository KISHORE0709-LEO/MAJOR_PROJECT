# CalmSpace Platform - System Architecture Diagram

## High-Level System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CALMSPACE PLATFORM                                   │
│              Emotion-Adaptive Support for Autistic Individuals               │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
│   MODULE 1       │      │   MODULE 2       │      │   MODULE 3       │
│   DETECTION      │─────▶│   RESPONSE       │─────▶│   PREDICTION     │
│   (COMPLETE)     │      │   (IN PROGRESS)  │      │   (PLANNED)      │
└──────────────────┘      └──────────────────┘      └──────────────────┘
     Real-time                Adaptive                 Proactive
     Sensing                  Therapy                  Prevention


---

## MODULE 1: Multimodal Emotional State Detection

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MODULE 1 ARCHITECTURE                               │
│                    Real-Time Emotion Detection System                        │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT SOURCES:
┌──────────────────┐                    ┌──────────────────┐
│   WEBCAM         │                    │   WEARABLE       │
│   Video Stream   │                    │   Sensor         │
│   30 FPS         │                    │   (BLE)          │
└────────┬─────────┘                    └────────┬─────────┘
         │                                       │
         │                                       │
         ▼                                       ▼
┌─────────────────────────────────┐   ┌─────────────────────────────────┐
│   SUB-SYSTEM A                  │   │   SUB-SYSTEM B                  │
│   Facial Expression Pipeline    │   │   Physiological Processing      │
├─────────────────────────────────┤   ├─────────────────────────────────┤
│                                 │   │                                 │
│ 1. Frame Capture (1 FPS)        │   │ 1. BPM Reading                  │
│    ↓                            │   │    ↓                            │
│ 2. Face Detection               │   │ 2. RR Interval Capture          │
│    (Haar Cascade/MTCNN)         │   │    ↓                            │
│    ↓                            │   │ 3. HRV Calculation (RMSSD)      │
│ 3. Face Crop & Resize (96x96)   │   │    ↓                            │
│    ↓                            │   │ 4. ANS State Mapping            │
│ 4. Landmark Detection           │   │    ↓                            │
│    (68-point Dlib/MediaPipe)    │   │ 5. Stress Score Generation      │
│    ↓                            │   │                                 │
│ 5. CNN Classification           │   │ OUTPUT:                         │
│    (Trained on AffectNet)       │   │ Physiological Score (4-vector)  │
│    ↓                            │   │ [Calm, Mild, Anxious, Overload] │
│ 6. 8-Class Probability          │   │                                 │
│    ↓                            │   │ Weight: 0.60                    │
│ 7. Map to 4 States              │   │                                 │
│                                 │   │                                 │
│ OUTPUT:                         │   │                                 │
│ Facial Score (4-vector)         │   │                                 │
│ [Calm, Mild, Anxious, Overload] │   │                                 │
│                                 │   │                                 │
│ Weight: 0.40                    │   │                                 │
└────────────┬────────────────────┘   └────────────┬────────────────────┘
             │                                     │
             │                                     │
             └──────────────┬──────────────────────┘
                            ▼
              ┌─────────────────────────────┐
              │   FUSION LAYER              │
              │   Weighted Combination      │
              ├─────────────────────────────┤
              │                             │
              │ Final_Score =               │
              │   (0.4 × Facial_Score) +    │
              │   (0.6 × Physio_Score)      │
              │                             │
              │ Tie-Breaking: Favor higher  │
              │ arousal state (safety-first)│
              └──────────────┬──────────────┘
                             ▼
              ┌─────────────────────────────┐
              │   OUTPUT (Every 1-2 sec)    │
              │                             │
              │   Emotional State:          │
              │   • Calm                    │
              │   • Mildly Stressed         │
              │   • Anxious                 │
              │   • Overloaded              │
              │                             │
              │   + Confidence Score        │
              └──────────────┬──────────────┘
                             │
                             ▼
                    WebSocket / Flask API
                             │
                             ▼
                      TO MODULE 2
```

### Key Technologies - Module 1:
- OpenCV (Video Capture & Face Detection)
- Dlib/MediaPipe (Facial Landmarks)
- CNN trained on AffectNet Dataset (~1M images)
- Bluetooth BLE (Wearable connectivity)
- Processing Latency: <500ms
- Hardware: Standard laptop (Intel i5, 8GB RAM)



---

## MODULE 2: Intelligent Interaction & Therapeutic Response

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MODULE 2 ARCHITECTURE                               │
│                  Adaptive Therapy & Caregiver Reporting                      │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT: Emotional State Stream from Module 1 (WebSocket, 500ms interval)
       ↓
┌──────────────────────────────────────────────────────────────────────────────┐
│                        PUBLISH-SUBSCRIBE ROUTER                              │
│                    (Distributes state to all subsystems)                     │
└───┬──────────────┬──────────────┬──────────────┬───────────────────────────┘
    │              │              │              │
    ▼              ▼              ▼              ▼
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐
│  F2.1   │  │  F2.2   │  │  F2.3   │  │     F2.4        │
│  EACC   │  │  SRTD   │  │ EGSSE   │  │     ACIR        │
└─────────┘  └─────────┘  └─────────┘  └─────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F2.1: EMOTION-ADAPTIVE CONVERSATIONAL COMPANION (EACC)                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │  Anthropic Claude API + Custom System Prompts                │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  THREE MODES:                                                               │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐               │
│  │ Practice Mode  │  │  Coach Mode    │  │  Debrief Mode  │               │
│  │ 12 Social      │  │  Message       │  │  Conversation  │               │
│  │ Scenarios      │  │  Rephrasing    │  │  Analysis      │               │
│  └────────────────┘  └────────────────┘  └────────────────┘               │
│                                                                             │
│  EMOTION-STATE ADAPTATION PROTOCOL:                                         │
│  ┌──────────────────────────────────────────────────────────┐              │
│  │ State      │ Sentence │ Vocabulary │ Behavior            │              │
│  ├────────────┼──────────┼────────────┼─────────────────────┤              │
│  │ Calm       │ 10-15 w  │ Full       │ Normal conversation │              │
│  │ Mild       │ 8-10 w   │ Simplified │ + Reassurance       │              │
│  │ Anxious    │ 4-6 w    │ Simple     │ Validation only     │              │
│  │ Overloaded │ 1-2 w    │ Icons      │ Pause + Alert       │              │
│  └──────────────────────────────────────────────────────────┘              │
│                                                                             │
│  OUTPUT: Adapted conversation response (<800ms latency)                     │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F2.2: REAL-TIME SENSORY-RESPONSIVE THERAPY DASHBOARD (SRTD)                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  DASHBOARD PANELS (React + WebSocket + CSS Variables):                     │
│  ┌────────────────────────────────────────────────────────────────┐        │
│  │ 1. Detected State Panel    │ 5. Heart Rate Panel               │        │
│  │    (Live emotion + conf.)  │    (BLE wearable - Fitbit)        │        │
│  ├────────────────────────────┼───────────────────────────────────┤        │
│  │ 2. Therapy Content Panel   │ 6. Auto-Adjustments Panel         │        │
│  │    • Tasks (ABA)           │    (Brightness/Audio/Color/Anim)  │        │
│  │    • Calming (Breathing)   │                                   │        │
│  │    • Stories (Social)      │                                   │        │
│  │    • Games                 │                                   │        │
│  ├────────────────────────────┼───────────────────────────────────┤        │
│  │ 3. Session Stats Panel     │ 7. Calming Tools Panel            │        │
│  │    (Calm %, adjustments)   │    (One-tap access)               │        │
│  ├────────────────────────────┼───────────────────────────────────┤        │
│  │ 4. Emotion Timeline Panel  │ 8. Therapist Notes Panel          │        │
│  │    (Timestamped history)   │    (AI-generated)                 │        │
│  └────────────────────────────┴───────────────────────────────────┘        │
│                                                                             │
│  AUTO-ADJUSTMENT SENSORY PROFILES:                                          │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │ State      │Bright│Audio│Color  │Anim   │Task  │Alert       │          │
│  ├────────────┼──────┼─────┼───────┼───────┼──────┼────────────┤          │
│  │ Calm       │ 100% │ 60% │Normal │Full   │Medium│None        │          │
│  │ Mild       │ 80%  │ 45% │Warm   │Reduced│Easy  │Notify      │          │
│  │ Anxious    │ 60%  │ 25% │Grey   │Minimal│V.Easy│Yellow alert│          │
│  │ Overloaded │ 30%  │ 0%  │Dark   │Off    │Paused│Red + Break │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  THERAPY CONTENT SOURCES:                                                   │
│  • ABA Tasks: Open ABA Curriculum (BACB-aligned)                           │
│  • Breathing: 4-7-8 & Box Breathing techniques                             │
│  • Music: 40Hz binaural beats (anxiety reduction)                          │
│  • Stories: Carol Gray's Social Stories framework                          │
│                                                                             │
│  OUTPUT: Adjusted environment + therapy content (<100ms)                    │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F2.3: EVIDENCE-BASED GAMIFIED SOCIAL SKILLS ENGINE (EGSSE)                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  GAME ENGINE: Phaser.js (Browser-based 2D)                                 │
│                                                                             │
│  THREE CONTENT CATEGORIES:                                                  │
│  ┌────────────────────────────────────────────────────────────┐            │
│  │ 1. Story Levels                                            │            │
│  │    • Group project, lunch queue, bullying scenarios        │            │
│  │    • Choice branches → character reactions → retry         │            │
│  │    • Target: Theory of Mind, social consequence prediction │            │
│  │                                                            │            │
│  │ 2. Emotion Mini-Games                                      │            │
│  │    • Match face to feeling                                 │            │
│  │    • Tone-of-voice recorder                                │            │
│  │    • Sarcasm detector                                      │            │
│  │    • Target: Emotion recognition, prosody                  │            │
│  │                                                            │            │
│  │ 3. Rule Challenges                                         │            │
│  │    • Turn-taking timer                                     │            │
│  │    • Volume meter                                          │            │
│  │    • Personal space radar                                  │            │
│  │    • Target: Pragmatic social rules                        │            │
│  └────────────────────────────────────────────────────────────┘            │
│                                                                             │
│  EMOTION-STATE INTEGRATION:                                                 │
│  • Anxious/Overloaded → Auto-pause + "Take a break" option                 │
│  • Mild Stress → Disable timers & leaderboards                             │
│                                                                             │
│  STATUS: PLANNED (3-level prototype scoped)                                 │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F2.4: AUTOMATED CAREGIVER INTELLIGENCE REPORT (ACIR)                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INPUT: Session Log Object (from SRTD)                                     │
│         ↓                                                                   │
│  ┌──────────────────────────────────────────────────────────┐              │
│  │  10-SECTION AUTO-GENERATED PDF REPORT:                   │              │
│  │                                                           │              │
│  │  1. Session Summary (date, duration, quality)            │              │
│  │  2. Emotional Journey Timeline (color-coded chart)       │              │
│  │  3. Sensory Trigger Log (specific events)                │              │
│  │  4. Task Performance (completion, accuracy, score)       │              │
│  │  5. Calming Tools Used (effectiveness tracking)          │              │
│  │  6. Heart Rate Summary (avg, peak, stress correlation)   │              │
│  │  7. Auto-Adjustments Log (full audit trail)              │              │
│  │  8. AI Observation (plain-language paragraph)            │              │
│  │  9. Recommendations (next session guidance)              │              │
│  │ 10. Progress vs Last Session (trend graphs)              │              │
│  └──────────────────────────────────────────────────────────┘              │
│                                                                             │
│  GENERATION: Puppeteer (browser) or ReportLab (Python)                     │
│  DELIVERY: Email + Caregiver web portal                                    │
│  PRIVACY: COPPA/GDPR/DPDP Act 2023 compliance framework                    │
│                                                                             │
│  OUTPUT: PDF report (end of session, async)                                │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                      SHARED SESSION CONTEXT OBJECT                          │
│  (Persists for session duration, feeds all subsystems + ACIR + Module 3)   │
│                                                                             │
│  • Timestamped emotional state transitions                                 │
│  • User interactions & conversation logs                                   │
│  • Auto-adjustments applied                                                │
│  • Task performance metrics                                                │
│  • Wearable physiological data                                             │
│  • Calming tool usage & effectiveness                                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Technologies - Module 2:
- React (Dashboard UI)
- WebSocket (Real-time state distribution)
- Anthropic Claude API (Conversational AI)
- Phaser.js (Game engine)
- Web Bluetooth API (Wearable integration)
- Puppeteer/ReportLab (PDF generation)



---

## MODULE 3: Beyond the Session - Daily Life & Predictive Prevention

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          MODULE 3 ARCHITECTURE                               │
│              Daily Life Continuity & Predictive Crisis Prevention            │
└─────────────────────────────────────────────────────────────────────────────┘

INPUT: Session data from Module 2 + Daily home check-ins
       ↓
┌──────────────────────────────────────────────────────────────────────────────┐
│                        LONGITUDINAL DATA PIPELINE                            │
└───┬──────────────────────────────────────────────────────────────────────┬───┘
    │                                                                      │
    ▼                                                                      ▼
┌─────────────────────────────────┐              ┌─────────────────────────────┐
│  F3.1: DAILY LIFE CONTINUITY    │              │  F3.2: PREDICTIVE CRISIS    │
│        ENGINE (DLCE)            │─────────────▶│        PREVENTION (PCPS)    │
│                                 │  Training    │                             │
│  (Data Collection)              │  Data        │  (ML Prediction)            │
└─────────────────────────────────┘              └─────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F3.1: DAILY LIFE CONTINUITY ENGINE (DLCE)                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  EVENING CHECK-IN RITUAL (5 minutes, 7:30pm default):                      │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │  Push Notification → Child opens app                         │          │
│  │         ↓                                                     │          │
│  │  Conversational Bot (from Module 2 EACC)                     │          │
│  │         ↓                                                     │          │
│  │  "How was today?" [Icons: Good / Okay / Hard]                │          │
│  │         ↓                                                     │          │
│  │  "What made it hard?" [Icons: Noisy / Unkind / Worried...]   │          │
│  │         ↓                                                     │          │
│  │  "Want breathing exercise?" [Yes / No]                       │          │
│  │         ↓                                                     │          │
│  │  Session logged → Parent notified                            │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  DAILY LOG STRUCTURE (Stored per child):                                   │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │ • Date & Day of Week                                         │          │
│  │ • Overall Day Rating (Good/Okay/Hard)                        │          │
│  │ • Primary Trigger (Noise/Transitions/Social/Other)           │          │
│  │ • Secondary Trigger (optional)                               │          │
│  │ • Physical Indicators (appetite, headache, etc.)             │          │
│  │ • Sleep Quality (previous night - parent input)              │          │
│  │ • Calming Tool Used (breathing, music, etc.)                 │          │
│  │ • Wearable HR Average (if connected)                         │          │
│  │ • Parent Observation (free text, optional)                   │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  WEEKLY HOME REPORT (Auto-generated every Sunday):                         │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │ 1. Week-at-a-Glance (7-day color-coded calendar)             │          │
│  │ 2. Trigger Frequency Chart (bar chart)                       │          │
│  │ 3. Sleep-Mood Correlation (scatter plot)                     │          │
│  │ 4. Calming Tool Effectiveness                                │          │
│  │ 5. Combined View (DLCE + Module 2 session data)              │          │
│  │ 6. AI Observation (plain-language summary)                   │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  DELIVERY: PDF via email + Caregiver web portal                            │
│  INTERFACE: Icon-first AAC design (38% faster response)                    │
│                                                                             │
│  OUTPUT: Longitudinal home data → feeds PCPS                                │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│ F3.2: PREDICTIVE CRISIS PREVENTION SYSTEM (PCPS)                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  DATA PIPELINE (3 Sources):                                                │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │ Source 1: Module 2 Session Logs                              │          │
│  │   • Emotion timeline, overload events, HR, adjustments       │          │
│  │                                                               │          │
│  │ Source 2: F3.1 DLCE Home Logs                                │          │
│  │   • Daily mood, triggers, sleep, wearable data (365/year)    │          │
│  │                                                               │          │
│  │ Source 3: Calendar & Schedule Data                           │          │
│  │   • School days, tests, transitions, time of year            │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                    ↓                                                        │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │         PERSONALIZED ML MODEL (Per Child)                    │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  TWO-STAGE MODELING APPROACH:                                               │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ STAGE 1: Rule-Based Pattern Detection (Weeks 1-4)             │       │
│  │                                                                 │       │
│  │  Deterministic rules from literature:                          │       │
│  │  • IF sleep_quality = 'poor' AND day = 'Monday'                │       │
│  │    THEN risk_score += 0.3                                      │       │
│  │  • IF trigger_frequency('noise') > 3 in last 7 days            │       │
│  │    THEN risk_score += 0.25                                     │       │
│  │  • IF heart_rate_avg > 85 BPM                                  │       │
│  │    THEN risk_score += 0.2                                      │       │
│  │                                                                 │       │
│  │  OUTPUT: Risk score 0.0 - 1.0                                  │       │
│  │  ADVANTAGE: Works from day 1, transparent, auditable           │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ STAGE 2: LSTM Classifier (Weeks 4+)                           │       │
│  │                                                                 │       │
│  │  ┌──────────────────────────────────────────────┐              │       │
│  │  │  Long Short-Term Memory Network              │              │       │
│  │  │  (Captures temporal dependencies)            │              │       │
│  │  └──────────────────────────────────────────────┘              │       │
│  │                                                                 │       │
│  │  INPUT: 14-day rolling window of all log fields                │       │
│  │  OUTPUT: Crisis probability + expected time window             │       │
│  │                                                                 │       │
│  │  TRAINING: Retrained weekly as new data arrives                │       │
│  │  PERSONALIZATION: Each child has their own model               │       │
│  │                                                                 │       │
│  │  WHY LSTM: Designed for sequential data with long-range        │       │
│  │            dependencies (e.g., 3 nights poor sleep → crisis)   │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ ALERT THRESHOLDER                                              │       │
│  │                                                                 │       │
│  │  Combined risk score → Alert level:                            │       │
│  │  • LOW: No alert                                               │       │
│  │  • MEDIUM: Proactive alert with recommendations                │       │
│  │  • HIGH: Urgent alert with immediate actions                   │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                    ↓                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐       │
│  │ EXPLAINABILITY LAYER                                           │       │
│  │                                                                 │       │
│  │  Feature importance from LSTM attention weights                │       │
│  │  → Plain-language reason for prediction                        │       │
│  │                                                                 │       │
│  │  Example: "Sleep was poor 3 nights. Last 3 Mondays were        │       │
│  │            rated Hard Day. Noise trigger appeared 4x."         │       │
│  └─────────────────────────────────────────────────────────────────┘       │
│                                                                             │
│  PROACTIVE ALERT EXAMPLE:                                                  │
│  ┌──────────────────────────────────────────────────────────────┐          │
│  │ [Tuesday 7:00am — CalmSpace Alert for Parent]                │          │
│  │                                                               │          │
│  │ Today's Risk Level: MEDIUM                                   │          │
│  │ Predicted window: 9:00am - 11:00am                           │          │
│  │                                                               │          │
│  │ Why: Sleep was poor for 2 nights. Last 3 Mondays were        │          │
│  │      rated Hard Day. Noise trigger appeared 4x this week.    │          │
│  │                                                               │          │
│  │ Recommended actions:                                         │          │
│  │ • Inform teacher: 'Reduce audio stimulation this morning'    │          │
│  │ • Pack noise-cancelling headphones                           │          │
│  │ • Brief therapist with this alert                            │          │
│  │                                                               │          │
│  │ This is a prediction, not a certainty. You know your         │          │
│  │ child best.                                                   │          │
│  └──────────────────────────────────────────────────────────────┘          │
│                                                                             │
│  MINIMUM DATA REQUIREMENT: 4 weeks of consistent DLCE check-ins            │
│  DELIVERY: Push notification / SMS / Email (configurable)                  │
│                                                                             │
│  OUTPUT: Proactive crisis alerts with actionable recommendations           │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                   MODULE 2 → MODULE 3 DATA DEPENDENCY                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  Module 2 Produces              →  Module 3 Consumes                       │
│  ────────────────────────────────────────────────────────────────          │
│  Session emotional timeline     →  PCPS training feature                   │
│  Overload event log             →  PCPS trigger frequency score            │
│  Heart rate data per session    →  PCPS physiological signature            │
│  Auto-adjustment effectiveness  →  DLCE weekly report                      │
│  AI session observation         →  DLCE combined report                    │
│                                                                             │
│  ⚠️  Module 3 cannot function without Module 2 data                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Technologies - Module 3:
- Firebase Cloud Messaging / APNs (Push notifications)
- LSTM Neural Network (TensorFlow/PyTorch)
- AWS SageMaker / Google Vertex AI (ML training pipeline)
- Icon-based AAC interface
- Longitudinal database (PostgreSQL/MongoDB)
- Explainable AI (Attention weights visualization)

