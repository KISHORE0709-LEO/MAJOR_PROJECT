# CalmSpace Platform - Design Document

## Document Information

**Project Name:** CalmSpace - Emotion-Adaptive Therapeutic Support System  
**Version:** 1.0  
**Date:** March 5, 2026  
**Status:** Active Development

---

## 1. Design Overview

### 1.1 Purpose
This document describes the technical design of the CalmSpace platform, including system architecture, component interactions, data models, algorithms, and implementation details.

### 1.2 Scope
The design covers all three modules:
- Module 1: Real-Time Emotion Detection
- Module 2: Adaptive Therapeutic Response
- Module 3: Predictive Crisis Prevention

### 1.3 Design Principles
- **Real-time responsiveness:** Sub-second latency for critical operations
- **ASD-specific adaptations:** Design choices informed by autism research
- **Evidence-based:** Grounded in peer-reviewed datasets and clinical literature
- **Privacy-first:** No raw video storage, encrypted data transmission
- **Scalable:** Horizontal scaling to support thousands of users
- **Maintainable:** Clean architecture, comprehensive testing

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                             │
│  • React Web Application                                    │
│  • WebSocket Client                                         │
│  • Phaser.js Game Engine                                    │
└─────────────────────────────────────────────────────────────┘
                         ▲ │
                         │ ▼ HTTPS / WSS
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│  • Flask/FastAPI Backend                                    │
│  • Module 1: Emotion Detection Pipeline                     │
│  • Module 2: Adaptive Response Engine                       │
│  • Module 3: Prediction System                              │
└─────────────────────────────────────────────────────────────┘
                         ▲ │
                         │ ▼
┌─────────────────────────────────────────────────────────────┐
│                    DATA LAYER                               │
│  • PostgreSQL (Longitudinal Data)                           │
│  • Redis (Session Context)                                  │
│  • S3/Cloud Storage (Models, Reports)                       │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| Frontend | React | Component-based, real-time updates |
| Backend | Flask/FastAPI | Python ecosystem, ML integration |
| Real-time | WebSocket | Low-latency bidirectional communication |
| Database | PostgreSQL | ACID compliance, complex queries |
| Cache | Redis | Fast session state management |
| ML Framework | TensorFlow/PyTorch | Industry standard, LSTM support |
| CV Library | OpenCV | Mature, well-documented |
| Game Engine | Phaser.js | Browser-based, no installation |

---

## 3. Module 1: Real-Time Emotion Detection

### 3.1 Architecture Overview

```
Webcam (30 FPS) ──┐
                  ├──▶ Processing Pipeline ──▶ Fusion ──▶ WebSocket
Wearable (BLE) ───┘                                         │
                                                            ▼
                                                       Module 2
```

### 3.2 Component Design

#### 3.2.1 Video Capture Component
```python
class VideoCaptureService:
    def __init__(self, camera_id=0, fps=30):
        self.cap = cv2.VideoCapture(camera_id)
        self.fps = fps
        self.frame_interval = 1.0 / fps
        
    def get_frame(self):
        """Capture single frame from webcam"""
        ret, frame = self.cap.read()
        if not ret:
            raise CameraException("Failed to capture frame")
        return cv2.resize(frame, (640, 480))
```

#### 3.2.2 Face Detection Component
```python
class FaceDetector:
    def __init__(self, method='haar'):
        if method == 'haar':
            self.detector = cv2.CascadeClassifier(
                cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
            )
        elif method == 'mtcnn':
            self.detector = MTCNN()
            
    def detect(self, frame):
        """Detect face bounding box"""
        if isinstance(self.detector, cv2.CascadeClassifier):
            gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
            faces = self.detector.detectMultiScale(gray, 1.3, 5)
            return faces[0] if len(faces) > 0 else None
        else:
            result = self.detector.detect_faces(frame)
            return result[0]['box'] if result else None
```

#### 3.2.3 Facial Landmark Detection
```python
class LandmarkDetector:
    def __init__(self, method='dlib'):
        if method == 'dlib':
            self.predictor = dlib.shape_predictor(
                'shape_predictor_68_face_landmarks.dat'
            )
        elif method == 'mediapipe':
            self.face_mesh = mp.solutions.face_mesh.FaceMesh()
            
    def detect_landmarks(self, frame, bbox):
        """Extract 68 facial landmarks"""
        # Implementation returns (x, y) coordinates for 68 points
        pass
```

#### 3.2.4 CNN Emotion Classifier
```python
class EmotionClassifier:
    def __init__(self, model_path='affectnet_cnn.h5'):
        self.model = tf.keras.models.load_model(model_path)
        self.emotion_map = {
            0: 'Neutral', 1: 'Happy', 2: 'Sad', 3: 'Surprise',
            4: 'Fear', 5: 'Disgust', 6: 'Anger', 7: 'Contempt'
        }
        self.state_map = {
            'Neutral': 'Calm', 'Happy': 'Calm',
            'Sad': 'Mildly Stressed', 'Contempt': 'Mildly Stressed',
            'Fear': 'Anxious', 'Surprise': 'Anxious',
            'Anger': 'Overloaded', 'Disgust': 'Overloaded'
        }
        
    def classify(self, face_image):
        """Classify emotion from 96x96 face image"""
        face_resized = cv2.resize(face_image, (96, 96))
        face_normalized = face_resized / 255.0
        face_batch = np.expand_dims(face_normalized, axis=0)
        
        predictions = self.model.predict(face_batch)[0]
        emotion_idx = np.argmax(predictions)
        emotion = self.emotion_map[emotion_idx]
        state = self.state_map[emotion]
        
        # Map to 4-state probability vector
        state_probs = self._map_to_4_states(predictions)
        return state_probs
        
    def _map_to_4_states(self, predictions):
        """Convert 8-class probabilities to 4-state vector"""
        calm = predictions[0] + predictions[1]  # Neutral + Happy
        mild = predictions[2] + predictions[7]  # Sad + Contempt
        anxious = predictions[3] + predictions[4]  # Surprise + Fear
        overloaded = predictions[5] + predictions[6]  # Disgust + Anger
        return np.array([calm, mild, anxious, overloaded])
```

#### 3.2.5 Wearable Integration
```python
class WearableService:
    def __init__(self):
        self.device = None
        self.rr_intervals = deque(maxlen=100)  # 10-second window at 10Hz
        
    async def connect(self, device_address):
        """Connect to Bluetooth BLE wearable"""
        self.device = await BleakClient(device_address)
        await self.device.start_notify(HR_CHARACTERISTIC_UUID, self._hr_callback)
        
    def _hr_callback(self, sender, data):
        """Handle heart rate data"""
        bpm = int(data[1])
        rr_interval = self._extract_rr_interval(data)
        self.rr_intervals.append(rr_interval)
        
    def calculate_hrv(self):
        """Calculate HRV using RMSSD method"""
        if len(self.rr_intervals) < 10:
            return None
            
        diffs = np.diff(list(self.rr_intervals))
        squared_diffs = diffs ** 2
        rmssd = np.sqrt(np.mean(squared_diffs))
        return rmssd
        
    def get_stress_score(self):
        """Map BPM and HRV to stress level"""
        bpm = self.rr_intervals[-1] if self.rr_intervals else 70
        hrv = self.calculate_hrv() or 50
        
        # Mapping logic based on clinical thresholds
        if bpm < 80 and hrv > 50:
            return np.array([0.7, 0.2, 0.05, 0.05])  # Calm
        elif bpm < 95 and hrv > 30:
            return np.array([0.2, 0.6, 0.15, 0.05])  # Mildly Stressed
        elif bpm < 110 and hrv > 20:
            return np.array([0.05, 0.15, 0.7, 0.1])  # Anxious
        else:
            return np.array([0.05, 0.05, 0.2, 0.7])  # Overloaded
```

#### 3.2.6 Multimodal Fusion
```python
class EmotionFusion:
    def __init__(self, facial_weight=0.4, physio_weight=0.6):
        self.w_facial = facial_weight
        self.w_physio = physio_weight
        self.states = ['Calm', 'Mildly Stressed', 'Anxious', 'Overloaded']
        
    def fuse(self, facial_vector, physio_vector):
        """Weighted linear combination with tie-breaking"""
        final_scores = (self.w_facial * facial_vector + 
                       self.w_physio * physio_vector)
        
        # Find maximum score
        max_score = np.max(final_scores)
        max_indices = np.where(final_scores == max_score)[0]
        
        # Tie-breaking: favor higher arousal state
        if len(max_indices) > 1:
            predicted_idx = max_indices[-1]  # Higher index = higher arousal
        else:
            predicted_idx = max_indices[0]
            
        predicted_state = self.states[predicted_idx]
        confidence = max_score
        
        return {
            'state': predicted_state,
            'confidence': float(confidence),
            'scores': final_scores.tolist(),
            'timestamp': time.time()
        }
```

### 3.3 Processing Pipeline

```python
class EmotionDetectionPipeline:
    def __init__(self):
        self.video_capture = VideoCaptureService()
        self.face_detector = FaceDetector(method='haar')
        self.landmark_detector = LandmarkDetector(method='dlib')
        self.emotion_classifier = EmotionClassifier()
        self.wearable_service = WearableService()
        self.fusion = EmotionFusion()
        
    async def process_frame(self):
        """Main processing loop - runs every 1-2 seconds"""
        # 1. Capture frame
        frame = self.video_capture.get_frame()
        
        # 2. Detect face
        bbox = self.face_detector.detect(frame)
        if bbox is None:
            return None
            
        # 3. Extract face region
        x, y, w, h = bbox
        face = frame[y:y+h, x:x+w]
        
        # 4. Detect landmarks (optional, for feature extraction)
        landmarks = self.landmark_detector.detect_landmarks(frame, bbox)
        
        # 5. Classify emotion
        facial_vector = self.emotion_classifier.classify(face)
        
        # 6. Get physiological stress score
        physio_vector = self.wearable_service.get_stress_score()
        
        # 7. Fuse modalities
        result = self.fusion.fuse(facial_vector, physio_vector)
        
        return result
```

### 3.4 Data Models

#### 3.4.1 Emotional State Message
```python
@dataclass
class EmotionalState:
    state: str  # 'Calm', 'Mildly Stressed', 'Anxious', 'Overloaded'
    confidence: float  # 0.0 - 1.0
    scores: List[float]  # [calm, mild, anxious, overloaded]
    timestamp: float
    facial_vector: List[float]
    physio_vector: List[float]
    bpm: Optional[int]
    hrv: Optional[float]
```

### 3.5 Performance Optimizations

1. **Frame Sampling:** Process 1 FPS instead of 30 FPS (30x reduction)
2. **Face Detection Caching:** Reuse bounding box for 5 frames if face hasn't moved
3. **Model Quantization:** Use TensorFlow Lite for faster inference
4. **Async Processing:** Non-blocking wearable data collection
5. **GPU Acceleration (Optional):** Use CUDA if available, but not required

---

## 4. Module 2: Adaptive Therapeutic Response

### 4.1 Architecture Overview

```
Emotional State Stream (WebSocket)
            │
            ▼
    Event Distribution Layer (Pub-Sub)
            │
    ┌───────┼───────┬───────┬───────┐
    ▼       ▼       ▼       ▼       ▼
  EACC    SRTD   EGSSE   ACIR   Context
```

### 4.2 Event Distribution Layer

```python
class EventDistributor:
    def __init__(self):
        self.subscribers = {
            'emotional_state': [],
            'user_interaction': [],
            'adjustment_made': [],
            'session_end': []
        }
        
    def subscribe(self, event_type, callback):
        """Register callback for event type"""
        self.subscribers[event_type].append(callback)
        
    def publish(self, event_type, data):
        """Notify all subscribers of event"""
        for callback in self.subscribers[event_type]:
            try:
                callback(data)
            except Exception as e:
                logger.error(f"Subscriber error: {e}")
```

### 4.3 Feature 2.1: Emotion-Adaptive Conversational Companion (EACC)

#### 4.3.1 Adaptive Prompt System
```python
class AdaptivePromptGenerator:
    def __init__(self):
        self.base_system_prompt = """You are a supportive companion for an 
        autistic child. Adjust your communication based on their emotional state."""
        
    def generate_prompt(self, emotional_state, mode, conversation_history):
        """Generate state-adapted system prompt"""
        
        # State-specific constraints
        constraints = {
            'Calm': {
                'max_words': 15,
                'vocabulary': 'full',
                'tone': 'encouraging and conversational'
            },
            'Mildly Stressed': {
                'max_words': 10,
                'vocabulary': 'simplified',
                'tone': 'reassuring and gentle'
            },
            'Anxious': {
                'max_words': 6,
                'vocabulary': 'simple',
                'tone': 'validating and calm'
            },
            'Overloaded': {
                'max_words': 2,
                'vocabulary': 'icons/emoji only',
                'tone': 'minimal, suggest break'
            }
        }
        
        state_constraint = constraints[emotional_state]
        
        prompt = f"""{self.base_system_prompt}
        
        Current emotional state: {emotional_state}
        Mode: {mode}
        
        CRITICAL CONSTRAINTS:
        - Maximum {state_constraint['max_words']} words per response
        - Use {state_constraint['vocabulary']} vocabulary
        - Tone: {state_constraint['tone']}
        
        {self._get_mode_instructions(mode)}
        """
        
        return prompt
        
    def _get_mode_instructions(self, mode):
        """Mode-specific instructions"""
        if mode == 'practice':
            return "Guide through social scenario with branching choices."
        elif mode == 'coach':
            return "Help rephrase message for better social communication."
        elif mode == 'debrief':
            return "Analyze conversation and provide constructive feedback."
```

#### 4.3.2 Claude API Integration
```python
class ConversationalAI:
    def __init__(self, api_key):
        self.client = anthropic.Anthropic(api_key=api_key)
        self.prompt_generator = AdaptivePromptGenerator()
        
    async def get_response(self, user_message, emotional_state, mode, history):
        """Get adaptive response from Claude"""
        
        # Generate state-adapted prompt
        system_prompt = self.prompt_generator.generate_prompt(
            emotional_state, mode, history
        )
        
        # Call Claude API
        response = await self.client.messages.create(
            model="claude-3-sonnet-20240229",
            max_tokens=100,
            system=system_prompt,
            messages=history + [{"role": "user", "content": user_message}]
        )
        
        assistant_message = response.content[0].text
        
        # Validate response meets constraints
        word_count = len(assistant_message.split())
        max_words = self._get_max_words(emotional_state)
        
        if word_count > max_words:
            # Truncate or regenerate
            assistant_message = self._truncate_response(assistant_message, max_words)
            
        return assistant_message
        
    def _get_max_words(self, state):
        return {'Calm': 15, 'Mildly Stressed': 10, 'Anxious': 6, 'Overloaded': 2}[state]
```

### 4.4 Feature 2.2: Sensory-Responsive Therapy Dashboard (SRTD)

#### 4.4.1 Sensory Adjustment Engine
```python
class SensoryAdjustmentEngine:
    def __init__(self):
        self.profiles = {
            'Calm': {
                'brightness': 1.0,
                'audio_volume': 0.6,
                'color_scheme': 'normal',
                'animation_speed': 1.0,
                'task_difficulty': 'medium'
            },
            'Mildly Stressed': {
                'brightness': 0.8,
                'audio_volume': 0.45,
                'color_scheme': 'warm',
                'animation_speed': 0.7,
                'task_difficulty': 'easy'
            },
            'Anxious': {
                'brightness': 0.6,
                'audio_volume': 0.25,
                'color_scheme': 'grayscale',
                'animation_speed': 0.3,
                'task_difficulty': 'very_easy'
            },
            'Overloaded': {
                'brightness': 0.3,
                'audio_volume': 0.0,
                'color_scheme': 'dark',
                'animation_speed': 0.0,
                'task_difficulty': 'paused'
            }
        }
        
    def get_adjustments(self, emotional_state):
        """Get sensory profile for current state"""
        return self.profiles[emotional_state]
        
    def apply_adjustments(self, profile):
        """Apply adjustments to UI (sent to frontend via WebSocket)"""
        adjustments = {
            'type': 'sensory_adjustment',
            'brightness': profile['brightness'],
            'audio_volume': profile['audio_volume'],
            'color_scheme': profile['color_scheme'],
            'animation_speed': profile['animation_speed'],
            'task_difficulty': profile['task_difficulty'],
            'timestamp': time.time()
        }
        return adjustments
```

#### 4.4.2 Dashboard State Manager
```python
class DashboardStateManager:
    def __init__(self):
        self.current_state = None
        self.state_history = []
        self.adjustment_log = []
        
    def update_state(self, emotional_state):
        """Update dashboard with new emotional state"""
        self.current_state = emotional_state
        self.state_history.append({
            'state': emotional_state['state'],
            'timestamp': emotional_state['timestamp'],
            'confidence': emotional_state['confidence']
        })
        
    def log_adjustment(self, adjustment):
        """Log sensory adjustment"""
        self.adjustment_log.append(adjustment)
        
    def get_session_stats(self):
        """Calculate session statistics"""
        if not self.state_history:
            return {}
            
        state_durations = defaultdict(float)
        for i in range(len(self.state_history) - 1):
            state = self.state_history[i]['state']
            duration = (self.state_history[i+1]['timestamp'] - 
                       self.state_history[i]['timestamp'])
            state_durations[state] += duration
            
        total_time = sum(state_durations.values())
        
        return {
            'total_duration': total_time,
            'state_percentages': {
                state: (duration / total_time * 100) 
                for state, duration in state_durations.items()
            },
            'adjustment_count': len(self.adjustment_log),
            'state_transitions': len(self.state_history)
        }
```

### 4.5 Feature 2.3: Gamified Social Skills Engine (EGSSE)

#### 4.5.1 Game State Manager
```python
class GameStateManager:
    def __init__(self):
        self.current_level = None
        self.paused = False
        self.timers_enabled = True
        
    def handle_emotional_state(self, state):
        """Adjust game based on emotional state"""
        if state in ['Anxious', 'Overloaded']:
            self.pause_game()
            self.show_break_option()
        elif state == 'Mildly Stressed':
            self.disable_timers()
            self.disable_leaderboards()
        else:  # Calm
            self.enable_all_features()
            
    def pause_game(self):
        """Pause game and show calming screen"""
        self.paused = True
        return {
            'action': 'pause',
            'message': 'Take a break 🌟',
            'show_breathing': True
        }
```

#### 4.5.2 Scenario Engine
```python
class SocialScenarioEngine:
    def __init__(self):
        self.scenarios = self._load_scenarios()
        
    def _load_scenarios(self):
        """Load 12 social scenarios"""
        return [
            {
                'id': 'lunch_queue',
                'title': 'Waiting in Lunch Queue',
                'description': 'Someone cuts in line in front of you',
                'choices': [
                    {'text': 'Say nothing', 'outcome': 'passive'},
                    {'text': 'Politely ask them to go to the back', 'outcome': 'assertive'},
                    {'text': 'Push them out of the way', 'outcome': 'aggressive'}
                ],
                'learning_goal': 'Assertive communication'
            },
            # ... 11 more scenarios
        ]
        
    def get_scenario(self, scenario_id):
        """Get scenario by ID"""
        return next(s for s in self.scenarios if s['id'] == scenario_id)
        
    def evaluate_choice(self, scenario_id, choice_idx):
        """Evaluate user's choice and provide feedback"""
        scenario = self.get_scenario(scenario_id)
        choice = scenario['choices'][choice_idx]
        
        feedback = {
            'passive': 'You stayed quiet. Sometimes it helps to speak up politely.',
            'assertive': 'Great job! You communicated clearly and respectfully.',
            'aggressive': 'That might hurt feelings. Try using calm words instead.'
        }
        
        return {
            'outcome': choice['outcome'],
            'feedback': feedback[choice['outcome']],
            'points': 10 if choice['outcome'] == 'assertive' else 5
        }
```

### 4.6 Feature 2.4: Automated Caregiver Intelligence Report (ACIR)

#### 4.6.1 Report Generator
```python
class ReportGenerator:
    def __init__(self):
        self.template_path = 'templates/session_report.html'
        
    def generate_report(self, session_context):
        """Generate comprehensive PDF report"""
        
        # 1. Session Summary
        summary = self._generate_summary(session_context)
        
        # 2. Emotional Journey Timeline
        timeline = self._generate_timeline_chart(session_context.state_history)
        
        # 3. Sensory Trigger Log
        triggers = self._identify_triggers(session_context)
        
        # 4. Task Performance
        performance = self._calculate_performance(session_context.task_log)
        
        # 5. Calming Tools Effectiveness
        calming_effectiveness = self._analyze_calming_tools(session_context)
        
        # 6. Heart Rate Summary
        hr_summary = self._summarize_heart_rate(session_context.hr_data)
        
        # 7. Auto-Adjustments Audit
        adjustments = session_context.adjustment_log
        
        # 8. AI Observations
        observations = self._generate_ai_observations(session_context)
        
        # 9. Recommendations
        recommendations = self._generate_recommendations(session_context)
        
        # 10. Progress Comparison
        progress = self._compare_with_previous(session_context)
        
        # Render HTML template
        html = self._render_template({
            'summary': summary,
            'timeline': timeline,
            'triggers': triggers,
            'performance': performance,
            'calming_effectiveness': calming_effectiveness,
            'hr_summary': hr_summary,
            'adjustments': adjustments,
            'observations': observations,
            'recommendations': recommendations,
            'progress': progress
        })
        
        # Convert to PDF
        pdf = self._html_to_pdf(html)
        
        return pdf
        
    def _generate_ai_observations(self, context):
        """Use Claude to generate plain-language observations"""
        prompt = f"""Analyze this therapy session and provide 2-3 key observations 
        in plain language for parents:
        
        - Session duration: {context.duration} minutes
        - Time in each state: {context.state_percentages}
        - Triggers identified: {context.triggers}
        - Tasks completed: {context.tasks_completed}
        
        Focus on patterns and actionable insights."""
        
        response = self.claude_client.messages.create(
            model="claude-3-sonnet-20240229",
            max_tokens=200,
            messages=[{"role": "user", "content": prompt}]
        )
        
        return response.content[0].text
```

### 4.7 Session Context Object

```python
@dataclass
class SessionContext:
    session_id: str
    user_id: str
    start_time: float
    end_time: Optional[float]
    
    # Emotional state tracking
    state_history: List[Dict]
    current_state: Optional[Dict]
    
    # User interactions
    conversation_log: List[Dict]
    task_log: List[Dict]
    game_log: List[Dict]
    
    # Sensory adjustments
    adjustment_log: List[Dict]
    
    # Physiological data
    hr_data: List[Dict]
    
    # Calming tools
    calming_tool_usage: List[Dict]
    
    # Triggers
    triggers: List[Dict]
    
    def to_dict(self):
        """Serialize for storage"""
        return asdict(self)
        
    @classmethod
    def from_dict(cls, data):
        """Deserialize from storage"""
        return cls(**data)
```

---

## 5. Module 3: Predictive Crisis Prevention

### 5.1 Architecture Overview

```
Session Data + Daily Check-ins
            │
            ▼
    Longitudinal Database
            │
    ┌───────┴───────┐
    ▼               ▼
  DLCE            PCPS
(Collection)   (Prediction)
```

### 5.2 Feature 3.1: Daily Life Continuity Engine (DLCE)

#### 5.2.1 Check-In Service
```python
class DailyCheckInService:
    def __init__(self):
        self.notification_service = NotificationService()
        self.conversational_ai = ConversationalAI()
        
    async def send_check_in_reminder(self, user_id, scheduled_time='19:30'):
        """Send push notification for evening check-in"""
        await self.notification_service.send_push(
            user_id=user_id,
            title="How was your day? 🌟",
            body="Take 5 minutes to check in with CalmSpace",
            scheduled_time=scheduled_time
        )
        
    async def conduct_check_in(self, user_id):
        """Interactive check-in flow"""
        responses = {}
        
        # Question 1: Overall day rating
        responses['day_rating'] = await self._ask_with_icons(
            user_id,
            question="How was today?",
            options=[
                {'icon': '😊', 'label': 'Good', 'value': 'good'},
                {'icon': '😐', 'label': 'Okay', 'value': 'okay'},
                {'icon': '😟', 'label': 'Hard', 'value': 'hard'}
            ]
        )
        
        # Question 2: Triggers (if day was hard)
        if responses['day_rating'] in ['okay', 'hard']:
            responses['triggers'] = await self._ask_with_icons(
                user_id,
                question="What made it hard?",
                options=[
                    {'icon': '🔊', 'label': 'Noisy', 'value': 'noise'},
                    {'icon': '😠', 'label': 'Unkind', 'value': 'social'},
                    {'icon': '😰', 'label': 'Worried', 'value': 'anxiety'},
                    {'icon': '🔄', 'label': 'Changes', 'value': 'transitions'},
                    {'icon': '❓', 'label': 'Other', 'value': 'other'}
                ],
                allow_multiple=True
            )
        
        # Question 3: Breathing exercise offer
        responses['breathing_accepted'] = await self._ask_with_icons(
            user_id,
            question="Want a breathing exercise?",
            options=[
                {'icon': '✓', 'label': 'Yes', 'value': True},
                {'icon': '✗', 'label': 'No', 'value': False}
            ]
        )
        
        # Save log
        await self._save_daily_log(user_id, responses)
        
        # Notify parent
        await self._notify_parent(user_id, responses)
        
        return responses
```

#### 5.2.2 Daily Log Model
```python
@dataclass
class DailyLog:
    log_id: str
    user_id: str
    date: datetime.date
    day_of_week: str
    
    # Check-in responses
    day_rating: str  # 'good', 'okay', 'hard'
    primary_trigger: Optional[str]
    secondary_trigger: Optional[str]
    
    # Additional data
    physical_indicators: List[str]  # ['headache', 'tired', 'no_appetite']
    sleep_quality: Optional[str]  # 'good', 'okay', 'poor' (parent input)
    calming_tool_used: Optional[str]
    wearable_hr_avg: Optional[float]
    parent_observation: Optional[str]
    
    # Metadata
    check_in_completed: bool
    check_in_time: Optional[datetime.time]
    
    def to_feature_vector(self):
        """Convert to ML feature vector"""
        return {
            'day_of_week': self._encode_day(self.day_of_week),
            'day_rating': self._encode_rating(self.day_rating),
            'trigger_noise': 1 if 'noise' in [self.primary_trigger, self.secondary_trigger] else 0,
            'trigger_social': 1 if 'social' in [self.primary_trigger, self.secondary_trigger] else 0,
            'trigger_anxiety': 1 if 'anxiety' in [self.primary_trigger, self.secondary_trigger] else 0,
            'trigger_transitions': 1 if 'transitions' in [self.primary_trigger, self.secondary_trigger] else 0,
            'sleep_quality': self._encode_sleep(self.sleep_quality),
            'hr_avg': self.wearable_hr_avg or 70.0,
            'physical_symptoms': len(self.physical_indicators)
        }
```

#### 5.2.3 Weekly Report Generator
```python
class WeeklyReportGenerator:
    def __init__(self):
        self.chart_generator = ChartGenerator()
        
    def generate_weekly_report(self, user_id, week_start):
        """Generate weekly home report"""
        
        # Fetch 7 days of logs
        logs = self._fetch_logs(user_id, week_start, days=7)
        
        # 1. Week-at-a-Glance Calendar
        calendar = self._generate_calendar(logs)
        
        # 2. Trigger Frequency Chart
        trigger_chart = self.chart_generator.bar_chart(
            data=self._count_triggers(logs),
            title="Trigger Frequency This Week"
        )
        
        # 3. Sleep-Mood Correlation
        sleep_mood_chart = self.chart_generator.scatter_plot(
            x=[log.sleep_quality for log in logs],
            y=[log.day_rating for log in logs],
            title="Sleep Quality vs. Day Rating"
        )
        
        # 4. Calming Tool Effectiveness
        calming_effectiveness = self._analyze_calming_tools(logs)
        
        # 5. Combined View (DLCE + Module 2 sessions)
        combined_view = self._merge_with_session_data(user_id, week_start)
        
        # 6. AI Observation
        ai_observation = self._generate_ai_summary(logs)
        
        # Generate PDF
        pdf = self._render_pdf({
            'calendar': calendar,
            'trigger_chart': trigger_chart,
            'sleep_mood_chart': sleep_mood_chart,
            'calming_effectiveness': calming_effectiveness,
            'combined_view': combined_view,
            'ai_observation': ai_observation
        })
        
        return pdf
```

### 5.3 Feature 3.2: Predictive Crisis Prevention System (PCPS)

#### 5.3.1 Rule-Based Predictor (Stage 1)
```python
class RuleBasedPredictor:
    def __init__(self):
        self.rules = [
            {
                'name': 'Poor Sleep + Monday',
                'condition': lambda data: data['sleep_quality'] == 'poor' and data['day_of_week'] == 'Monday',
                'risk_score': 0.3
            },
            {
                'name': 'High Noise Trigger Frequency',
                'condition': lambda data: data['noise_trigger_count_7d'] > 3,
                'risk_score': 0.25
            },
            {
                'name': 'Elevated Heart Rate',
                'condition': lambda data: data['hr_avg'] > 85,
                'risk_score': 0.2
            },
            {
                'name': 'Multiple Hard Days',
                'condition': lambda data: data['hard_day_count_7d'] >= 3,
                'risk_score': 0.35
            },
            {
                'name': 'Upcoming Transition',
                'condition': lambda data: data['has_transition_event'],
                'risk_score': 0.25
            }
        ]
        
    def predict(self, feature_data):
        """Calculate risk score using rules"""
        risk_score = 0.0
        triggered_rules = []
        
        for rule in self.rules:
            if rule['condition'](feature_data):
                risk_score += rule['risk_score']
                triggered_rules.append(rule['name'])
                
        # Cap at 1.0
        risk_score = min(risk_score, 1.0)
        
        # Classify risk level
        if risk_score < 0.3:
            risk_level = 'LOW'
        elif risk_score < 0.6:
            risk_level = 'MEDIUM'
        else:
            risk_level = 'HIGH'
            
        return {
            'risk_score': risk_score,
            'risk_level': risk_level,
            'triggered_rules': triggered_rules,
            'method': 'rule_based'
        }
```

#### 5.3.2 LSTM Predictor (Stage 2)
```python
class LSTMCrisisPredictor:
    def __init__(self, model_path=None):
        if model_path:
            self.model = tf.keras.models.load_model(model_path)
        else:
            self.model = self._build_model()
            
    def _build_model(self):
        """Build LSTM architecture"""
        model = tf.keras.Sequential([
            tf.keras.layers.LSTM(64, return_sequences=True, input_shape=(14, 10)),
            tf.keras.layers.Dropout(0.2),
            tf.keras.layers.LSTM(32),
            tf.keras.layers.Dropout(0.2),
            tf.keras.layers.Dense(16, activation='relu'),
            tf.keras.layers.Dense(1, activation='sigmoid')  # Crisis probability
        ])
        
        model.compile(
            optimizer='adam',
            loss='binary_crossentropy',
            metrics=['accuracy', 'precision', 'recall']
        )
        
        return model
        
    def prepare_sequence(self, daily_logs):
        """Convert 14 days of logs to LSTM input"""
        # Ensure we have 14 days
        if len(daily_logs) < 14:
            # Pad with zeros
            padding = [self._zero_vector() for _ in range(14 - len(daily_logs))]
            daily_logs = padding + daily_logs
            
        # Convert to feature vectors
        sequence = np.array([log.to_feature_vector() for log in daily_logs[-14:]])
        
        # Reshape for LSTM: (batch_size, timesteps, features)
        return sequence.reshape(1, 14, -1)
        
    def predict(self, daily_logs):
        """Predict crisis probability"""
        sequence = self.prepare_sequence(daily_logs)
        
        crisis_prob = self.model.predict(sequence)[0][0]
        
        # Classify risk level
        if crisis_prob < 0.3:
            risk_level = 'LOW'
        elif crisis_prob < 0.6:
            risk_level = 'MEDIUM'
        else:
            risk_level = 'HIGH'
            
        # Get attention weights for explainability
        attention_weights = self._get_attention_weights(sequence)
        
        return {
            'risk_score': float(crisis_prob),
            'risk_level': risk_level,
            'attention_weights': attention_weights,
            'method': 'lstm'
        }
        
    def train(self, training_data, labels, epochs=50):
        """Train model on historical data"""
        X = np.array([self.prepare_sequence(logs) for logs in training_data])
        y = np.array(labels)
        
        history = self.model.fit(
            X, y,
            epochs=epochs,
            batch_size=32,
            validation_split=0.2,
            callbacks=[
                tf.keras.callbacks.EarlyStopping(patience=5),
                tf.keras.callbacks.ModelCheckpoint('best_model.h5', save_best_only=True)
            ]
        )
        
        return history
```

#### 5.3.3 Hybrid Predictor
```python
class HybridCrisisPredictor:
    def __init__(self):
        self.rule_based = RuleBasedPredictor()
        self.lstm = LSTMCrisisPredictor()
        self.min_data_days = 28  # 4 weeks
        
    def predict(self, user_id):
        """Predict crisis risk using appropriate method"""
        
        # Fetch historical data
        daily_logs = self._fetch_daily_logs(user_id, days=28)
        
        # Check if we have enough data for LSTM
        if len(daily_logs) < self.min_data_days:
            # Use rule-based predictor
            feature_data = self._aggregate_features(daily_logs)
            prediction = self.rule_based.predict(feature_data)
        else:
            # Use LSTM predictor
            prediction = self.lstm.predict(daily_logs)
            
        # Generate explanation
        explanation = self._generate_explanation(prediction, daily_logs)
        
        # Add recommendations
        recommendations = self._generate_recommendations(prediction, daily_logs)
        
        return {
            **prediction,
            'explanation': explanation,
            'recommendations': recommendations,
            'predicted_window': self._estimate_time_window(prediction)
        }
```

#### 5.3.4 Alert Service
```python
class CrisisAlertService:
    def __init__(self):
        self.notification_service = NotificationService()
        self.predictor = HybridCrisisPredictor()
        
    async def check_and_alert(self, user_id):
        """Check risk and send alert if needed"""
        
        prediction = self.predictor.predict(user_id)
        
        if prediction['risk_level'] in ['MEDIUM', 'HIGH']:
            await self._send_alert(user_id, prediction)
            
    async def _send_alert(self, user_id, prediction):
        """Send proactive crisis alert to caregivers"""
        
        # Get caregiver contacts
        caregivers = self._get_caregivers(user_id)
        
        # Format alert message
        message = f"""
        CalmSpace Alert for {self._get_child_name(user_id)}
        
        Today's Risk Level: {prediction['risk_level']}
        Predicted window: {prediction['predicted_window']}
        
        Why: {prediction['explanation']}
        
        Recommended actions:
        {self._format_recommendations(prediction['recommendations'])}
        
        This is a prediction, not a certainty. You know your child best.
        """
        
        # Send via multiple channels
        for caregiver in caregivers:
            if caregiver.push_enabled:
                await self.notification_service.send_push(
                    caregiver.user_id, 
                    title=f"CalmSpace Alert: {prediction['risk_level']} Risk",
                    body=message
                )
            if caregiver.sms_enabled:
                await self.notification_service.send_sms(
                    caregiver.phone,
                    message
                )
            if caregiver.email_enabled:
                await self.notification_service.send_email(
                    caregiver.email,
                    subject=f"CalmSpace Alert: {prediction['risk_level']} Risk",
                    body=message
                )
```

### 5.4 Explainability Layer

```python
class ExplainabilityEngine:
    def __init__(self):
        self.claude_client = anthropic.Anthropic()
        
    def generate_explanation(self, prediction, daily_logs):
        """Generate plain-language explanation"""
        
        # Extract key patterns
        patterns = self._extract_patterns(daily_logs)
        
        # Use Claude to generate explanation
        prompt = f"""Explain why we're predicting {prediction['risk_level']} 
        crisis risk for an autistic child, based on these patterns:
        
        {json.dumps(patterns, indent=2)}
        
        Write 2-3 sentences in plain language for parents. Focus on specific,
        actionable observations."""
        
        response = self.claude_client.messages.create(
            model="claude-3-sonnet-20240229",
            max_tokens=150,
            messages=[{"role": "user", "content": prompt}]
        )
        
        return response.content[0].text
        
    def _extract_patterns(self, daily_logs):
        """Extract key patterns from logs"""
        recent_logs = daily_logs[-7:]  # Last 7 days
        
        return {
            'poor_sleep_nights': sum(1 for log in recent_logs if log.sleep_quality == 'poor'),
            'hard_days': sum(1 for log in recent_logs if log.day_rating == 'hard'),
            'most_common_trigger': self._most_common_trigger(recent_logs),
            'trigger_frequency': self._count_triggers(recent_logs),
            'avg_heart_rate': np.mean([log.wearable_hr_avg for log in recent_logs if log.wearable_hr_avg]),
            'day_of_week_pattern': self._analyze_day_pattern(recent_logs)
        }
```

---

## 6. Data Models

### 6.1 Database Schema

#### 6.1.1 Users Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    date_of_birth DATE NOT NULL,
    diagnosis VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6.1.2 Caregivers Table
```sql
CREATE TABLE caregivers (
    caregiver_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    name VARCHAR(255) NOT NULL,
    relationship VARCHAR(50),
    email VARCHAR(255),
    phone VARCHAR(20),
    push_enabled BOOLEAN DEFAULT TRUE,
    sms_enabled BOOLEAN DEFAULT FALSE,
    email_enabled BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6.1.3 Sessions Table
```sql
CREATE TABLE sessions (
    session_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    duration_seconds INTEGER,
    quality_rating FLOAT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6.1.4 Emotional States Table
```sql
CREATE TABLE emotional_states (
    state_id UUID PRIMARY KEY,
    session_id UUID REFERENCES sessions(session_id),
    state VARCHAR(50) NOT NULL,
    confidence FLOAT NOT NULL,
    facial_scores JSONB,
    physio_scores JSONB,
    bpm INTEGER,
    hrv FLOAT,
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_emotional_states_session ON emotional_states(session_id);
CREATE INDEX idx_emotional_states_timestamp ON emotional_states(timestamp);
```

#### 6.1.5 Daily Logs Table
```sql
CREATE TABLE daily_logs (
    log_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    date DATE NOT NULL,
    day_of_week VARCHAR(10),
    day_rating VARCHAR(20),
    primary_trigger VARCHAR(50),
    secondary_trigger VARCHAR(50),
    physical_indicators JSONB,
    sleep_quality VARCHAR(20),
    calming_tool_used VARCHAR(50),
    wearable_hr_avg FLOAT,
    parent_observation TEXT,
    check_in_completed BOOLEAN DEFAULT FALSE,
    check_in_time TIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, date)
);

CREATE INDEX idx_daily_logs_user_date ON daily_logs(user_id, date);
```

#### 6.1.6 Adjustments Table
```sql
CREATE TABLE adjustments (
    adjustment_id UUID PRIMARY KEY,
    session_id UUID REFERENCES sessions(session_id),
    adjustment_type VARCHAR(50),
    from_value FLOAT,
    to_value FLOAT,
    emotional_state VARCHAR(50),
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6.1.7 Tasks Table
```sql
CREATE TABLE tasks (
    task_id UUID PRIMARY KEY,
    session_id UUID REFERENCES sessions(session_id),
    task_type VARCHAR(50),
    task_name VARCHAR(255),
    difficulty VARCHAR(20),
    completed BOOLEAN DEFAULT FALSE,
    accuracy FLOAT,
    duration_seconds INTEGER,
    timestamp TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### 6.1.8 Predictions Table
```sql
CREATE TABLE predictions (
    prediction_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    prediction_date DATE NOT NULL,
    risk_score FLOAT NOT NULL,
    risk_level VARCHAR(20) NOT NULL,
    method VARCHAR(50),
    explanation TEXT,
    recommendations JSONB,
    predicted_window VARCHAR(50),
    alert_sent BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_predictions_user_date ON predictions(user_id, prediction_date);
```

### 6.2 Redis Cache Structure

```python
# Session context (temporary, expires after session)
session:{session_id} = {
    "user_id": "...",
    "start_time": 1234567890,
    "current_state": {...},
    "state_history": [...],
    "conversation_log": [...],
    "adjustment_log": [...],
    "hr_data": [...]
}
# TTL: 24 hours

# Real-time emotional state (for WebSocket distribution)
emotional_state:{user_id} = {
    "state": "Calm",
    "confidence": 0.85,
    "timestamp": 1234567890
}
# TTL: 5 seconds

# Wearable connection status
wearable:{user_id} = {
    "connected": true,
    "device_name": "Mi Band 7",
    "last_reading": 1234567890
}
# TTL: 60 seconds
```

---

## 7. API Design

### 7.1 REST API Endpoints

#### 7.1.1 Authentication
```
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
```

#### 7.1.2 Users
```
GET    /api/v1/users/{user_id}
PUT    /api/v1/users/{user_id}
GET    /api/v1/users/{user_id}/caregivers
POST   /api/v1/users/{user_id}/caregivers
```

#### 7.1.3 Sessions
```
POST   /api/v1/sessions                    # Start new session
GET    /api/v1/sessions/{session_id}       # Get session details
PUT    /api/v1/sessions/{session_id}/end   # End session
GET    /api/v1/sessions/{session_id}/report # Get session report
```

#### 7.1.4 Emotional States
```
GET    /api/v1/sessions/{session_id}/states
POST   /api/v1/sessions/{session_id}/states
```

#### 7.1.5 Daily Logs
```
GET    /api/v1/users/{user_id}/daily-logs
POST   /api/v1/users/{user_id}/daily-logs
GET    /api/v1/users/{user_id}/daily-logs/{date}
PUT    /api/v1/users/{user_id}/daily-logs/{date}
```

#### 7.1.6 Predictions
```
GET    /api/v1/users/{user_id}/predictions
POST   /api/v1/users/{user_id}/predictions/generate
GET    /api/v1/users/{user_id}/predictions/latest
```

#### 7.1.7 Reports
```
GET    /api/v1/users/{user_id}/reports/weekly?week_start={date}
GET    /api/v1/sessions/{session_id}/report
```

### 7.2 WebSocket Events

#### 7.2.1 Client → Server
```javascript
// Connect to session
{
  "type": "session.connect",
  "session_id": "uuid",
  "user_id": "uuid"
}

// User interaction
{
  "type": "user.interaction",
  "interaction_type": "task_completed",
  "data": {...}
}

// Request adjustment
{
  "type": "adjustment.request",
  "adjustment_type": "brightness",
  "value": 0.8
}
```

#### 7.2.2 Server → Client
```javascript
// Emotional state update
{
  "type": "emotional_state.update",
  "state": "Calm",
  "confidence": 0.85,
  "timestamp": 1234567890
}

// Sensory adjustment
{
  "type": "sensory.adjustment",
  "brightness": 0.8,
  "audio_volume": 0.45,
  "color_scheme": "warm",
  "animation_speed": 0.7
}

// AI response
{
  "type": "ai.response",
  "message": "That's a great question!",
  "mode": "practice"
}

// Alert
{
  "type": "alert",
  "level": "warning",
  "message": "Taking a break might help"
}
```

---

## 8. Security Design

### 8.1 Authentication & Authorization

```python
class AuthService:
    def __init__(self):
        self.jwt_secret = os.getenv('JWT_SECRET')
        self.token_expiry = 3600  # 1 hour
        
    def generate_token(self, user_id, role):
        """Generate JWT token"""
        payload = {
            'user_id': user_id,
            'role': role,
            'exp': datetime.utcnow() + timedelta(seconds=self.token_expiry)
        }
        return jwt.encode(payload, self.jwt_secret, algorithm='HS256')
        
    def verify_token(self, token):
        """Verify JWT token"""
        try:
            payload = jwt.decode(token, self.jwt_secret, algorithms=['HS256'])
            return payload
        except jwt.ExpiredSignatureError:
            raise AuthException("Token expired")
        except jwt.InvalidTokenError:
            raise AuthException("Invalid token")
```

### 8.2 Role-Based Access Control

```python
class RBACMiddleware:
    PERMISSIONS = {
        'child': ['read:own_data', 'write:check_in'],
        'caregiver': ['read:child_data', 'write:observations', 'read:reports'],
        'therapist': ['read:child_data', 'write:therapy_content', 'read:reports'],
        'admin': ['*']
    }
    
    def check_permission(self, user_role, required_permission):
        """Check if role has permission"""
        role_permissions = self.PERMISSIONS.get(user_role, [])
        return required_permission in role_permissions or '*' in role_permissions
```

### 8.3 Data Encryption

```python
class EncryptionService:
    def __init__(self):
        self.key = Fernet.generate_key()
        self.cipher = Fernet(self.key)
        
    def encrypt_pii(self, data):
        """Encrypt personally identifiable information"""
        return self.cipher.encrypt(data.encode()).decode()
        
    def decrypt_pii(self, encrypted_data):
        """Decrypt PII"""
        return self.cipher.decrypt(encrypted_data.encode()).decode()
```

### 8.4 Privacy Compliance

```python
class PrivacyService:
    def anonymize_for_research(self, user_data):
        """Anonymize data for research purposes"""
        return {
            'user_id': hashlib.sha256(user_data['user_id'].encode()).hexdigest(),
            'age': user_data['age'],
            'diagnosis': user_data['diagnosis'],
            # Remove all PII
            'session_data': self._remove_pii(user_data['session_data'])
        }
        
    def export_user_data(self, user_id):
        """Export all user data (GDPR right to data portability)"""
        # Collect all data associated with user
        pass
        
    def delete_user_data(self, user_id):
        """Delete all user data (GDPR right to erasure)"""
        # Delete from all tables
        pass
```

---

## 9. Performance Optimization

### 9.1 Caching Strategy

```python
class CacheManager:
    def __init__(self):
        self.redis_client = redis.Redis()
        
    def cache_session_context(self, session_id, context, ttl=86400):
        """Cache session context in Redis"""
        self.redis_client.setex(
            f"session:{session_id}",
            ttl,
            json.dumps(context)
        )
        
    def get_session_context(self, session_id):
        """Retrieve cached session context"""
        data = self.redis_client.get(f"session:{session_id}")
        return json.loads(data) if data else None
```

### 9.2 Database Optimization

```sql
-- Indexes for common queries
CREATE INDEX idx_emotional_states_session_timestamp 
ON emotional_states(session_id, timestamp DESC);

CREATE INDEX idx_daily_logs_user_date_desc 
ON daily_logs(user_id, date DESC);

-- Partitioning for large tables
CREATE TABLE emotional_states_2026_q1 
PARTITION OF emotional_states 
FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
```

### 9.3 Async Processing

```python
class AsyncTaskQueue:
    def __init__(self):
        self.celery_app = Celery('calmspace')
        
    @celery_app.task
    def generate_report_async(self, session_id):
        """Generate report asynchronously"""
        report_generator = ReportGenerator()
        report = report_generator.generate_report(session_id)
        # Save and email report
        
    @celery_app.task
    def train_lstm_model_async(self, user_id):
        """Train personalized LSTM model asynchronously"""
        predictor = LSTMCrisisPredictor()
        training_data = self._fetch_training_data(user_id)
        predictor.train(training_data)
```

---

## 10. Testing Strategy

### 10.1 Unit Tests

```python
class TestEmotionFusion(unittest.TestCase):
    def setUp(self):
        self.fusion = EmotionFusion()
        
    def test_fusion_calm_state(self):
        """Test fusion with calm state"""
        facial = np.array([0.7, 0.2, 0.05, 0.05])
        physio = np.array([0.6, 0.3, 0.05, 0.05])
        
        result = self.fusion.fuse(facial, physio)
        
        self.assertEqual(result['state'], 'Calm')
        self.assertGreater(result['confidence'], 0.6)
        
    def test_tie_breaking_favors_higher_arousal(self):
        """Test tie-breaking rule"""
        facial = np.array([0.5, 0.2, 0.2, 0.1])
        physio = np.array([0.2, 0.2, 0.5, 0.1])
        
        result = self.fusion.fuse(facial, physio)
        
        # Should favor Anxious over Calm due to tie-breaking
        self.assertEqual(result['state'], 'Anxious')
```

### 10.2 Integration Tests

```python
class TestModule1Integration(unittest.TestCase):
    def test_end_to_end_pipeline(self):
        """Test complete Module 1 pipeline"""
        pipeline = EmotionDetectionPipeline()
        
        # Mock video frame and wearable data
        frame = self._load_test_frame()
        wearable_data = {'bpm': 75, 'hrv': 55}
        
        result = pipeline.process_frame()
        
        self.assertIsNotNone(result)
        self.assertIn(result['state'], ['Calm', 'Mildly Stressed', 'Anxious', 'Overloaded'])
        self.assertGreater(result['confidence'], 0.0)
```

### 10.3 Performance Tests

```python
class TestPerformance(unittest.TestCase):
    def test_module1_latency(self):
        """Test Module 1 processing latency"""
        pipeline = EmotionDetectionPipeline()
        
        start_time = time.time()
        result = pipeline.process_frame()
        end_time = time.time()
        
        latency = (end_time - start_time) * 1000  # ms
        
        self.assertLess(latency, 500, "Latency exceeds 500ms requirement")
```

---

## 11. Deployment

### 11.1 Docker Configuration

```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libopencv-dev \
    libdlib-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose ports
EXPOSE 8000 8001

# Run application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 11.2 Docker Compose

```yaml
version: '3.8'

services:
  backend:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/calmspace
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
      
  db:
    image: postgres:14
    environment:
      - POSTGRES_DB=calmspace
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
      
  redis:
    image: redis:7
    ports:
      - "6379:6379"
      
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  postgres_data:
```

### 11.3 CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: |
          pip install -r requirements.txt
          pytest tests/
          
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: |
          docker-compose up -d
```

---

## 12. Monitoring & Logging

### 12.1 Logging Configuration

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('calmspace.log'),
        logging.StreamHandler()
    ]
)

logger = logging.getLogger('calmspace')
```

### 12.2 Metrics Collection

```python
from prometheus_client import Counter, Histogram

# Metrics
emotion_detections = Counter('emotion_detections_total', 'Total emotion detections')
processing_latency = Histogram('processing_latency_seconds', 'Processing latency')
api_requests = Counter('api_requests_total', 'Total API requests', ['endpoint', 'method'])
```

---

## 13. Conclusion

This design document provides a comprehensive technical blueprint for the CalmSpace platform. The architecture is designed to be scalable, maintainable, and privacy-compliant while delivering real-time adaptive therapeutic support for autistic individuals.

Key design decisions:
- Multimodal fusion with ASD-specific weighting
- Event-driven architecture for Module 2
- Hybrid prediction system (rule-based + LSTM)
- Privacy-first approach (no raw video storage)
- Comprehensive testing and monitoring

---

**Document Version:** 1.0  
**Last Updated:** March 5, 2026  
**Status:** Active Development  
**Next Review:** June 5, 2026
