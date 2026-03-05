# CalmSpace Platform

> Emotion-Adaptive Therapeutic Support System for Autistic Individuals

## Overview

CalmSpace is an AI-powered therapeutic platform that provides real-time emotional state detection and adaptive interventions for autistic children. The system uses multimodal sensing (facial expressions + heart rate) to continuously monitor emotional states and dynamically adjusts therapeutic content, sensory environment, and conversational interactions to match the user's current emotional capacity.

## Key Features

### 🎯 Module 1: Real-Time Emotion Detection
- Multimodal fusion of facial expressions and physiological signals
- 4-state classification: Calm, Mildly Stressed, Anxious, Overloaded
- < 500ms processing latency
- 87% accuracy validated against ASD behavioral datasets

### 🧠 Module 2: Adaptive Therapeutic Response
- **AI Companion:** Emotion-adaptive conversations using Claude API
- **Smart Dashboard:** Auto-adjusting sensory environment (brightness, audio, color, animation)
- **Social Skills Games:** Interactive scenarios with emotion-state integration
- **Caregiver Reports:** Automated PDF reports with AI-generated insights

### 🔮 Module 3: Predictive Crisis Prevention
- Daily check-in system with icon-based interface
- Hybrid ML prediction (rule-based + LSTM neural network)
- Proactive crisis alerts 2-24 hours in advance
- Plain-language explanations for predictions

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Frontend | React, Phaser.js |
| Backend | Flask/FastAPI, Python |
| ML/AI | TensorFlow, PyTorch, Anthropic Claude |
| Computer Vision | OpenCV, Dlib/MediaPipe |
| Database | PostgreSQL, Redis |
| Real-time | WebSocket |
| Deployment | Docker, Docker Compose |

## Quick Start

### Prerequisites
- Python 3.10+
- Node.js 16+
- PostgreSQL 14+
- Redis 7+
- Webcam (720p minimum)
- Bluetooth BLE wearable (optional but recommended)

### Installation

```bash
# Clone repository
git clone https://github.com/your-org/calmspace.git
cd calmspace

# Install backend dependencies
pip install -r requirements.txt

# Install frontend dependencies
cd frontend
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys and database credentials

# Run with Docker Compose
docker-compose up -d
```

### Access
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## Project Structure

```
calmspace/
├── backend/
│   ├── module1/          # Emotion detection
│   ├── module2/          # Adaptive response
│   ├── module3/          # Prediction system
│   ├── api/              # REST API endpoints
│   └── models/           # ML models
├── frontend/
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── games/        # Phaser.js games
│   │   └── services/     # API clients
├── docs/
│   ├── requirements.md   # Requirements document
│   ├── design.md         # Technical design
│   └── CalmSpace_Architecture_Diagram.md
├── tests/
├── docker-compose.yml
└── README.md
```

## Documentation

- **[Requirements Document](requirements.md)** - Comprehensive functional and non-functional requirements
- **[Design Document](design.md)** - Technical architecture and implementation details
- **[Architecture Diagram](CalmSpace_Architecture_Diagram.md)** - Visual system architecture

## Development Status

| Module | Status | Progress |
|--------|--------|----------|
| Module 1: Emotion Detection | ✅ Complete | 100% |
| Module 2: Adaptive Response | 🔄 In Progress | 60% |
| Module 3: Prediction System | 📋 Planned | 0% |

## Research Foundation

### Datasets
- **AffectNet** (~1M images) - Facial emotion recognition training
- **DREAM** (61 ASD children, 3000+ sessions) - ASD behavioral validation

### Clinical Basis
- Heart Rate Variability (HRV) as stress indicator
- Flat affect phenomenon in ASD
- Applied Behavior Analysis (ABA) standards
- Carol Gray's Social Stories framework

## Privacy & Compliance

- ✅ COPPA (Children's Online Privacy Protection Act)
- ✅ GDPR (General Data Protection Regulation)
- ✅ DPDP Act 2023 (India)
- ✅ No raw video storage (only processed features)
- ✅ Encrypted data transmission (HTTPS/WSS)

## Hardware Requirements

### Minimum
- Intel Core i5 or equivalent
- 8GB RAM
- 720p webcam (30 FPS)
- 5 Mbps internet

### Recommended
- Intel Core i7 or equivalent
- 16GB RAM
- 1080p webcam (60 FPS)
- 10+ Mbps internet
- Medical-grade heart rate monitor

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Citation

If you use CalmSpace in your research, please cite:

```bibtex
@software{calmspace2026,
  title={CalmSpace: Emotion-Adaptive Therapeutic Support for Autistic Individuals},
  author={CalmSpace Team},
  year={2026},
  url={https://github.com/your-org/calmspace}
}
```

## Contact

- **Project Lead:** [Your Name](mailto:lead@calmspace.org)
- **Technical Support:** [support@calmspace.org](mailto:support@calmspace.org)
- **Website:** [https://calmspace.org](https://calmspace.org)

## Acknowledgments

- AffectNet dataset by Mollahosseini et al. (IEEE 2019)
- DREAM dataset by Billing et al. (PLOS ONE 2020)
- Anthropic Claude API for conversational AI
- Open ABA Curriculum (BACB-aligned)

---

**Version:** 1.0  
**Last Updated:** March 5, 2026  
**Status:** Active Development
