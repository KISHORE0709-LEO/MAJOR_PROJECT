# CalmSpace Platform - Requirements Document

## Document Information

**Project Name:** CalmSpace - Emotion-Adaptive Therapeutic Support System  
**Version:** 1.0  
**Date:** March 5, 2026  
**Status:** Active Development

---

## 1. Executive Summary

CalmSpace is an emotion-adaptive therapeutic platform designed specifically for autistic individuals. The system addresses the critical gap in existing digital therapy platforms by providing real-time emotional state detection and dynamic therapeutic adaptation. The platform combines multimodal sensing, intelligent response systems, and predictive analytics to deliver personalized, continuous support that extends beyond traditional therapy sessions.

---

## 2. Project Objectives

### 2.1 Primary Objectives
- Develop a real-time emotion detection system with < 500ms latency
- Create adaptive therapeutic interventions that respond to emotional states
- Implement predictive crisis prevention using machine learning
- Provide comprehensive reporting for caregivers and therapists
- Ensure COPPA/GDPR/DPDP Act 2023 compliance

### 2.2 Success Criteria
- Emotion classification accuracy ≥ 87%
- System response time < 100ms for environmental adjustments
- User engagement rate ≥ 75% for daily check-ins
- Crisis prediction lead time: 2-24 hours
- Caregiver satisfaction score ≥ 4.5/5.0

---

## 3. Stakeholders

### 3.1 Primary Users
- **Autistic Children (Ages 3-12):** Primary end-users of the therapeutic platform
- **Parents/Caregivers:** Monitor progress, receive alerts, review reports
- **Therapists/Clinicians:** Configure therapy content, review session data

### 3.2 Secondary Stakeholders
- **Teachers/Educators:** Receive crisis alerts, implement recommendations
- **Researchers:** Access anonymized data for ASD research
- **System Administrators:** Maintain platform infrastructure

---

## 4. Functional Requirements

### 4.1 Module 1: Real-Time Emotion Detection

#### FR1.1 Facial Expression Recognition
- **FR1.1.1** System SHALL capture video frames from webcam at 30 FPS
- **FR1.1.2** System SHALL detect faces using Haar Cascade or MTCNN
- **FR1.1.3** System SHALL extract 68 facial landmarks using Dlib/MediaPipe
- **FR1.1.4** System SHALL classify emotions using CNN trained on AffectNet dataset
- **FR1.1.5** System SHALL map 8 emotion classes to 4 project states (Calm, Mildly Stressed, Anxious, Overloaded)

#### FR1.2 Physiological Signal Processing
- **FR1.2.1** System SHALL connect to Bluetooth BLE wearable devices
- **FR1.2.2** System SHALL capture heart rate (BPM) data in real-time
- **FR1.2.3** System SHALL calculate HRV using RMSSD method over 10-second windows
- **FR1.2.4** System SHALL map BPM and HRV to emotional stress levels
- **FR1.2.5** System SHALL handle wearable disconnection gracefully

#### FR1.3 Multimodal Fusion
- **FR1.3.1** System SHALL apply weighted fusion: 40% facial, 60% physiological
- **FR1.3.2** System SHALL implement tie-breaking rule favoring higher arousal state
- **FR1.3.3** System SHALL output emotional state classification every 1-2 seconds
- **FR1.3.4** System SHALL include confidence score (0.0-1.0) with each classification
- **FR1.3.5** System SHALL transmit state via WebSocket to Module 2

#### FR1.4 Performance Requirements
- **FR1.4.1** End-to-end processing latency SHALL be < 500ms
- **FR1.4.2** System SHALL operate on Intel i5 / 8GB RAM without GPU
- **FR1.4.3** Emotion classification accuracy SHALL be ≥ 87%

---

### 4.2 Module 2: Adaptive Therapeutic Response

#### FR2.1 Emotion-Adaptive Conversational Companion (EACC)

##### FR2.1.1 Interaction Modes
- **FR2.1.1.1** System SHALL provide Practice Mode with 12 social scenarios
- **FR2.1.1.2** System SHALL provide Coach Mode for real-time message rephrasing
- **FR2.1.1.3** System SHALL provide Debrief Mode for conversation analysis

##### FR2.1.2 Adaptive Communication
- **FR2.1.2.1** System SHALL adjust sentence length based on emotional state:
  - Calm: 10-15 words
  - Mildly Stressed: 8-10 words
  - Anxious: 4-6 words
  - Overloaded: 1-2 words with icons/emoji
- **FR2.1.2.2** System SHALL simplify vocabulary as stress increases
- **FR2.1.2.3** System SHALL pause conversation and alert caregiver when Overloaded
- **FR2.1.2.4** Response latency SHALL be < 800ms

#### FR2.2 Sensory-Responsive Therapy Dashboard (SRTD)

##### FR2.2.1 Dashboard Panels
- **FR2.2.1.1** System SHALL display current emotional state with confidence level
- **FR2.2.1.2** System SHALL display live heart rate from wearable
- **FR2.2.1.3** System SHALL provide therapy content (ABA tasks, breathing, stories, games)
- **FR2.2.1.4** System SHALL show auto-adjustment controls (brightness, audio, color, animation)
- **FR2.2.1.5** System SHALL display session statistics (time in each state, adjustments)
- **FR2.2.1.6** System SHALL show emotion timeline with timestamps
- **FR2.2.1.7** System SHALL provide one-tap calming tools
- **FR2.2.1.8** System SHALL allow therapist notes (AI-generated + manual)

##### FR2.2.2 Automatic Sensory Adjustments
- **FR2.2.2.1** System SHALL adjust environment based on emotional state:
  - Calm: 100% brightness, 60% audio, normal color, full animation, medium tasks
  - Mildly Stressed: 80% brightness, 45% audio, warm color, reduced animation, easy tasks
  - Anxious: 60% brightness, 25% audio, grayscale, minimal animation, very easy tasks
  - Overloaded: 30% brightness, 0% audio, dark mode, no animation, paused tasks
- **FR2.2.2.2** Adjustment latency SHALL be < 100ms
- **FR2.2.2.3** System SHALL log all adjustments with timestamps

##### FR2.2.3 Therapy Content
- **FR2.2.3.1** System SHALL provide ABA tasks from Open ABA Curriculum
- **FR2.2.3.2** System SHALL provide breathing exercises (4-7-8, Box Breathing)
- **FR2.2.3.3** System SHALL provide 40Hz binaural beats for anxiety reduction
- **FR2.2.3.4** System SHALL provide Social Stories using Carol Gray's framework

#### FR2.3 Gamified Social Skills Engine (EGSSE)

##### FR2.3.1 Game Categories
- **FR2.3.1.1** System SHALL provide Story Levels with branching narratives
- **FR2.3.1.2** System SHALL provide Emotion Mini-Games (face matching, tone recognition, sarcasm detection)
- **FR2.3.1.3** System SHALL provide Social Rule Challenges (turn-taking, volume control, personal space)

##### FR2.3.2 Emotion-State Integration
- **FR2.3.2.1** System SHALL auto-pause games when Anxious/Overloaded
- **FR2.3.2.2** System SHALL disable timers and competitive elements when Mildly Stressed
- **FR2.3.2.3** System SHALL offer "Take a break" option during stress

#### FR2.4 Automated Caregiver Intelligence Report (ACIR)

##### FR2.4.1 Report Generation
- **FR2.4.1.1** System SHALL generate PDF report at end of each session
- **FR2.4.1.2** Report SHALL include 10 sections:
  1. Session Summary (date, duration, quality rating)
  2. Emotional Journey Timeline (color-coded chart)
  3. Sensory Trigger Log (specific events)
  4. Task Performance Metrics (completion, accuracy, scores)
  5. Calming Tools Effectiveness
  6. Heart Rate Summary (average, peak, stress correlation)
  7. Auto-Adjustments Audit Trail
  8. AI Observations (plain-language insights)
  9. Recommendations (next session guidance)
  10. Progress Comparison (trend graphs vs. previous sessions)

##### FR2.4.2 Report Delivery
- **FR2.4.2.1** System SHALL deliver report via email
- **FR2.4.2.2** System SHALL make report available in caregiver web portal
- **FR2.4.2.3** System SHALL comply with COPPA/GDPR/DPDP Act 2023

#### FR2.5 Session Context Management
- **FR2.5.1** System SHALL maintain shared session context object
- **FR2.5.2** Context SHALL include: emotional state transitions, user interactions, conversation logs, auto-adjustments, task performance, wearable data, calming tool usage, trigger events
- **FR2.5.3** Context SHALL persist throughout session duration
- **FR2.5.4** Context SHALL feed all Module 2 features and Module 3

---

### 4.3 Module 3: Predictive Crisis Prevention

#### FR3.1 Daily Life Continuity Engine (DLCE)

##### FR3.1.1 Evening Check-In
- **FR3.1.1.1** System SHALL send push notification at 7:30 PM (configurable)
- **FR3.1.1.2** System SHALL use conversational bot from Module 2 EACC
- **FR3.1.1.3** System SHALL ask "How was today?" with icon options (Good/Okay/Hard)
- **FR3.1.1.4** System SHALL ask "What made it hard?" with trigger icons (Noisy/Unkind/Worried/Changes/Other)
- **FR3.1.1.5** System SHALL offer breathing exercise
- **FR3.1.1.6** Check-in duration SHALL be ≤ 5 minutes
- **FR3.1.1.7** System SHALL use icon-first AAC design

##### FR3.1.2 Daily Log Structure
- **FR3.1.2.1** System SHALL capture: date, day of week, overall rating, primary trigger, secondary trigger, physical indicators, sleep quality, calming tool used, wearable HR average, parent observation
- **FR3.1.2.2** System SHALL store logs per child
- **FR3.1.2.3** System SHALL notify parent after check-in completion

##### FR3.1.3 Weekly Home Report
- **FR3.1.3.1** System SHALL generate weekly report every Sunday
- **FR3.1.3.2** Report SHALL include: week-at-a-glance calendar, trigger frequency chart, sleep-mood correlation, calming tool effectiveness, combined view (DLCE + Module 2), AI observation
- **FR3.1.3.3** System SHALL deliver report via PDF email and web portal

#### FR3.2 Predictive Crisis Prevention System (PCPS)

##### FR3.2.1 Data Pipeline
- **FR3.2.1.1** System SHALL ingest data from 3 sources:
  - Module 2 session logs (emotion timeline, overload events, HR, adjustments)
  - F3.1 DLCE home logs (daily mood, triggers, sleep, wearable data)
  - Calendar & schedule data (school days, tests, transitions)

##### FR3.2.2 Two-Stage Modeling
- **FR3.2.2.1** Stage 1 (Weeks 1-4): System SHALL use rule-based pattern detection
  - IF sleep_quality = 'poor' AND day = 'Monday' THEN risk_score += 0.3
  - IF trigger_frequency('noise') > 3 in last 7 days THEN risk_score += 0.25
  - IF heart_rate_avg > 85 BPM THEN risk_score += 0.2
- **FR3.2.2.2** Stage 2 (Weeks 4+): System SHALL use LSTM neural network
  - Input: 14-day rolling window of all log fields
  - Output: Crisis probability + expected time window
  - Training: Retrained weekly as new data arrives
  - Personalization: Each child has unique model

##### FR3.2.3 Alert System
- **FR3.2.3.1** System SHALL classify risk as LOW/MEDIUM/HIGH
- **FR3.2.3.2** System SHALL send proactive alerts for MEDIUM/HIGH risk
- **FR3.2.3.3** Alert SHALL include: risk level, predicted time window, plain-language explanation, recommended actions
- **FR3.2.3.4** System SHALL deliver alerts via push notification/SMS/email (configurable)
- **FR3.2.3.5** Minimum data requirement: 4 weeks of consistent DLCE check-ins

##### FR3.2.4 Explainability
- **FR3.2.4.1** System SHALL provide plain-language explanation for predictions
- **FR3.2.4.2** System SHALL use LSTM attention weights for feature importance
- **FR3.2.4.3** Explanation SHALL identify specific contributing factors

---

## 5. Non-Functional Requirements

### 5.1 Performance
- **NFR5.1.1** Module 1 emotion detection latency: < 500ms
- **NFR5.1.2** Module 2 environment adjustment latency: < 100ms
- **NFR5.1.3** Module 2 conversational response time: < 800ms
- **NFR5.1.4** State update frequency: 1-2 seconds
- **NFR5.1.5** System SHALL support concurrent sessions for 100+ users

### 5.2 Reliability
- **NFR5.2.1** System uptime SHALL be ≥ 99.5%
- **NFR5.2.2** System SHALL handle wearable disconnection without crashing
- **NFR5.2.3** System SHALL recover from API failures gracefully
- **NFR5.2.4** System SHALL implement automatic session state recovery

### 5.3 Scalability
- **NFR5.3.1** System SHALL scale horizontally to support 10,000+ users
- **NFR5.3.2** Database SHALL handle 365 daily logs per child per year
- **NFR5.3.3** ML training pipeline SHALL support per-child model personalization

### 5.4 Security
- **NFR5.4.1** All data transmission SHALL use HTTPS/WSS encryption
- **NFR5.4.2** System SHALL implement role-based access control (RBAC)
- **NFR5.4.3** System SHALL NOT store raw video footage
- **NFR5.4.4** System SHALL anonymize data for research purposes
- **NFR5.4.5** System SHALL comply with COPPA, GDPR, DPDP Act 2023

### 5.5 Usability
- **NFR5.5.1** Dashboard SHALL be accessible via web browser (Chrome, Firefox, Safari, Edge)
- **NFR5.5.2** Interface SHALL use icon-first AAC design for child users
- **NFR5.5.3** System SHALL provide tooltips and help documentation
- **NFR5.5.4** Caregiver portal SHALL be mobile-responsive

### 5.6 Compatibility
- **NFR5.6.1** System SHALL support Windows, macOS, Linux
- **NFR5.6.2** System SHALL support Bluetooth BLE wearables (Mi Band, Fitbit, etc.)
- **NFR5.6.3** System SHALL work with standard webcams (720p minimum)
- **NFR5.6.4** Minimum hardware: Intel i5, 8GB RAM

### 5.7 Maintainability
- **NFR5.7.1** Code SHALL follow PEP 8 (Python) and Airbnb (JavaScript) style guides
- **NFR5.7.2** System SHALL include comprehensive unit and integration tests
- **NFR5.7.3** System SHALL provide logging and monitoring dashboards
- **NFR5.7.4** System SHALL support automated deployment (CI/CD)

### 5.8 Accessibility
- **NFR5.8.1** System SHALL comply with WCAG 2.1 Level AA
- **NFR5.8.2** System SHALL support screen readers
- **NFR5.8.3** System SHALL provide keyboard navigation
- **NFR5.8.4** System SHALL support high contrast mode

---

## 6. Data Requirements

### 6.1 Data Sources
- **DR6.1.1** AffectNet dataset (~1M images) for CNN training
- **DR6.1.2** DREAM dataset (61 ASD children) for behavioral validation
- **DR6.1.3** User-generated data (sessions, check-ins, wearable data)

### 6.2 Data Storage
- **DR6.2.1** Session context: Redis/In-Memory (temporary)
- **DR6.2.2** Longitudinal data: PostgreSQL/MongoDB (persistent)
- **DR6.2.3** ML models: AWS S3 / Google Cloud Storage
- **DR6.2.4** Reports: PDF files in cloud storage

### 6.3 Data Retention
- **DR6.3.1** Session data: 2 years
- **DR6.3.2** Daily check-in logs: 2 years
- **DR6.3.3** Reports: 5 years
- **DR6.3.4** Anonymized research data: Indefinite

### 6.4 Data Privacy
- **DR6.4.1** Personal data SHALL be encrypted at rest and in transit
- **DR6.4.2** Users SHALL have right to data export
- **DR6.4.3** Users SHALL have right to data deletion
- **DR6.4.4** System SHALL obtain parental consent for children under 13

---

## 7. Integration Requirements

### 7.1 External APIs
- **IR7.1.1** Anthropic Claude API for conversational AI
- **IR7.1.2** AWS SageMaker / Google Vertex AI for ML training
- **IR7.1.3** Firebase Cloud Messaging / APNs for push notifications
- **IR7.1.4** Email service (SendGrid, AWS SES) for report delivery

### 7.2 Hardware Integration
- **IR7.2.1** Webcam via OpenCV VideoCapture
- **IR7.2.2** Bluetooth BLE wearables via Web Bluetooth API
- **IR7.2.3** Standard input devices (keyboard, mouse, touchscreen)

### 7.3 Third-Party Libraries
- **IR7.3.1** OpenCV (video processing)
- **IR7.3.2** Dlib/MediaPipe (facial landmarks)
- **IR7.3.3** TensorFlow/PyTorch (ML framework)
- **IR7.3.4** React (frontend framework)
- **IR7.3.5** Flask/FastAPI (backend framework)
- **IR7.3.6** Phaser.js (game engine)

---

## 8. Constraints

### 8.1 Technical Constraints
- **C8.1.1** System must operate on consumer-grade hardware (no GPU required)
- **C8.1.2** Real-time processing latency must be < 500ms
- **C8.1.3** System must work with standard webcams and wearables

### 8.2 Regulatory Constraints
- **C8.2.1** Must comply with COPPA (children under 13)
- **C8.2.2** Must comply with GDPR (EU users)
- **C8.2.3** Must comply with DPDP Act 2023 (India users)
- **C8.2.4** Must obtain IRB approval for research data collection

### 8.3 Budget Constraints
- **C8.3.1** Development budget: TBD
- **C8.3.2** Infrastructure costs: TBD
- **C8.3.3** API costs (Claude, ML services): TBD

### 8.4 Timeline Constraints
- **C8.4.1** Module 1: Complete (✓)
- **C8.4.2** Module 2: 6 months (in progress)
- **C8.4.3** Module 3: 4 months (planned)
- **C8.4.4** Clinical validation: 3 months
- **C8.4.5** Production deployment: 2 months

---

## 9. Assumptions and Dependencies

### 9.1 Assumptions
- **A9.1.1** Users have stable internet connection (5+ Mbps)
- **A9.1.2** Users have access to webcam and wearable device
- **A9.1.3** Caregivers will complete daily check-ins consistently
- **A9.1.4** AffectNet and DREAM datasets remain accessible
- **A9.1.5** Anthropic Claude API remains available and affordable

### 9.2 Dependencies
- **D9.2.1** Module 2 depends on Module 1 emotional state stream
- **D9.2.2** Module 3 depends on Module 2 session data
- **D9.2.3** PCPS requires 4 weeks of DLCE data before activation
- **D9.2.4** Report generation depends on session context completeness
- **D9.2.5** ML training depends on sufficient user data accumulation

---

## 10. Acceptance Criteria

### 10.1 Module 1 Acceptance
- ✓ Emotion classification accuracy ≥ 87%
- ✓ Processing latency < 500ms
- ✓ Successful integration with Module 2 via WebSocket
- ✓ Graceful handling of wearable disconnection

### 10.2 Module 2 Acceptance
- [ ] All 4 features (EACC, SRTD, EGSSE, ACIR) implemented
- [ ] Environment adjustment latency < 100ms
- [ ] Conversational response time < 800ms
- [ ] PDF reports generated successfully
- [ ] Session context persists correctly

### 10.3 Module 3 Acceptance
- [ ] Daily check-in completion rate ≥ 75%
- [ ] Weekly reports generated automatically
- [ ] LSTM model achieves reasonable prediction accuracy
- [ ] Crisis alerts delivered within 5 minutes
- [ ] Explainability layer provides clear reasoning

### 10.4 System-Wide Acceptance
- [ ] System uptime ≥ 99.5%
- [ ] Security audit passed
- [ ] COPPA/GDPR/DPDP compliance verified
- [ ] User acceptance testing completed
- [ ] Clinical validation study shows positive outcomes

---

## 11. Glossary

| Term | Definition |
|------|------------|
| ABA | Applied Behavior Analysis - evidence-based therapy for ASD |
| AAC | Augmentative and Alternative Communication |
| ASD | Autism Spectrum Disorder |
| BLE | Bluetooth Low Energy |
| BPM | Beats Per Minute (heart rate) |
| CNN | Convolutional Neural Network |
| COPPA | Children's Online Privacy Protection Act |
| DPDP | Digital Personal Data Protection Act (India, 2023) |
| GDPR | General Data Protection Regulation (EU) |
| HRV | Heart Rate Variability |
| LSTM | Long Short-Term Memory (neural network) |
| MTCNN | Multi-Task Cascaded Convolutional Networks |
| RMSSD | Root Mean Square of Successive Differences (HRV metric) |
| WebSocket | Protocol for real-time bidirectional communication |

---

## 12. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | March 5, 2026 | CalmSpace Team | Initial requirements document |

---

**Document Status:** Active  
**Next Review Date:** June 5, 2026  
**Approval Required From:** Product Owner, Technical Lead, Clinical Advisor
