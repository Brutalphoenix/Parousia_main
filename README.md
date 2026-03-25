# 🛡️ Human Firewall

**Human Firewall** is an enterprise-grade cybersecurity platform that combines AI-powered threat detection with employee security training to protect organizations from phishing attacks, social engineering, and financial fraud.

## ✨ Overview

Human Firewall leverages a hybrid detection engine that merges machine learning algorithms with heuristic rule-based analysis to provide real-time protection against evolving cyber threats. The platform offers comprehensive email security, URL scanning, payment fraud detection, and interactive security awareness training in a unified solution.

## 🚀 Core Features

### 📧 **Email Security**
- **AI-Powered Email Analysis**: Hybrid detection using Deep Neural Networks (TF-IDF + Logistic Regression) combined with heuristic rules
- **Gmail Integration**: Seamless monitoring of Google Workspace accounts for real-time threat detection
- **Multi-layered Scanning**: Analyzes headers, content, attachments, and embedded URLs for phishing indicators

### 🔗 **URL Protection**
- **Real-time URL Scanner**: Domain reputation checks and brand spoofing detection
- **Typosquatting Detection**: Identifies malicious domains that mimic legitimate brands
- **Browser Extension**: Manifest V3 Chrome extension providing proactive URL interception and warnings

### 💳 **Payment Fraud Prevention**
- **UPI Fraud Detection**: Real-time analysis of UPI IDs and payment URLs
- **Suspicious Pattern Recognition**: Detects fraudulent handles, keywords, and spoofing attempts
- **Financial Transaction Security**: Protects against payment-based social engineering attacks

### 👥 **User Training & Awareness**
- **Interactive Training Simulator**: Hands-on phishing identification exercises
- **Security Awareness Programs**: Comprehensive employee education modules
- **Risk Assessment**: Individual and organizational security posture evaluation

### 📊 **Analytics & Management**
- **Admin Dashboard**: Real-time monitoring of organization-wide security posture
- **Threat Intelligence**: Detailed logs and analytics of detected threats
- **Exportable Reports**: CSV/Excel reports for compliance and management review
- **Multilingual Support**: English, Hindi, and Kannada language support

## 🧠 Detection Engine Architecture

### Hybrid Detection System
Our two-tier approach ensures maximum accuracy and minimal false positives:

1. **Machine Learning Layer**
   - Linguistic pattern analysis
   - Sentiment and structural feature detection
   - Trained on large-scale phishing datasets
   - Continuous model improvement

2. **Heuristic Rule Layer**
   - Urgency and pressure tactic detection
   - Authority spoofing identification
   - Credential request pattern analysis
   - Domain age and SSL verification
   - Brand impersonation detection

### Advanced Threat Indicators
- **Social Engineering Patterns**: Psychological manipulation tactics
- **Technical Vulnerabilities**: Exploitable system weaknesses
- **Behavioral Analysis**: Anomalous user activity detection
- **Contextual Threat Assessment**: Situation-aware risk evaluation

## 🛠️ Technology Stack

### Frontend Technologies
- **Framework**: [Next.js 14](https://nextjs.org/) with App Router
- **Language**: [TypeScript](https://www.typescriptlang.org/) for type safety
- **State Management**: React Context API with optimized re-rendering
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with custom design system
- **Animations**: [Framer Motion](https://www.framer.com/motion/) for smooth interactions
- **Data Visualization**: [Recharts](https://recharts.org/) and [D3.js](https://d3js.org/)
- **Icons**: [Lucide React](https://lucide.dev/) for consistent iconography
- **Internationalization**: [next-intl](https://next-intl-docs.vercel.app/) for multi-language support

### Backend Infrastructure
- **API Framework**: [FastAPI](https://fastapi.tiangolo.com/) with async support
- **Language**: Python 3.9+ with performance optimizations
- **Machine Learning**: Scikit-learn, Pandas, NumPy, Joblib
- **Data Validation**: Pydantic for robust API schemas
- **Model Persistence**: Joblib for efficient model loading

### Cloud Services & Integration
- **Authentication**: Firebase Auth with enterprise-grade security
- **Database**: Firebase Cloud Firestore for real-time data sync
- **Email Integration**: Google Gmail API with OAuth 2.0
- **Deployment**: Render.com for scalable backend hosting

## 📦 Installation & Setup

### Prerequisites
Ensure you have the following installed:
- **Node.js**: v18.0.0 or higher
- **Python**: v3.9 or higher with pip
- **Git**: For version control
- **Google Account**: For Gmail API access

### Quick Start Guide

#### 1. Clone the Repository
```bash
git clone https://github.com/your-username/humanfirewall.git
cd humanfirewall
```

#### 2. Environment Configuration
```bash
# Copy environment template
cp .env.example .env.local

# Edit with your configuration
# Firebase credentials, Gmail API keys, etc.
```

#### 3. Frontend Installation
```bash
npm install
```

#### 4. Backend Setup
```bash
cd backend
pip install -r requirements.txt
python main.py  # Verify ML models load correctly
```

## 🚀 Running the Application

### Option 1: Automated Startup (Recommended)
```bash
# Windows users
./run_all.bat

# This will simultaneously start:
# - Backend server: https://humanfirewall-backend.onrender.com
# - Frontend server: http://localhost:3000
```

### Option 2: Manual Startup

#### Backend Server
```bash
cd backend
python main.py
# Server runs on: https://humanfirewall-backend.onrender.com
```

#### Frontend Application
```bash
# In root directory
npm run dev
# Application runs on: http://localhost:3000
```

### Development Mode
```bash
# For development with hot reload
npm run dev:debug
```

## 🔌 Browser Extension Setup

### Chrome/Edge Installation
1. Open your browser and navigate to `chrome://extensions/` (Chrome) or `edge://extensions/` (Edge)
2. Enable **Developer mode** in the top-right corner
3. Click **Load unpacked** and select the `extension/` folder
4. Grant necessary permissions when prompted
5. The **URL Analyser** will now actively monitor and protect your browsing

### Extension Features
- Real-time URL scanning before page load
- Visual warnings for suspicious domains
- Detailed threat analysis reports
- Silent mode for non-intrusive protection

## 🧪 Testing & Quality Assurance

### End-to-End Testing
The project uses **Playwright** for comprehensive E2E testing:

#### Install Test Dependencies
```bash
npx playwright install
```

#### Run Test Suite
```bash
# Run all tests
npx playwright test

# Run specific test file
npx playwright test tests/security-scenarios.spec.ts

# Run tests with UI mode
npx playwright test --ui
```

#### Test Coverage
- **Security Scenarios**: Phishing detection accuracy
- **User Workflows**: Complete application flows
- **Cross-browser Testing**: Chrome, Firefox, Safari compatibility
- **Performance Testing**: Load time and responsiveness

### Unit Testing
```bash
# Backend unit tests
cd backend
python -m pytest tests/

# Frontend component tests
npm run test
```

## 📁 Project Architecture

```
humanfirewall/
├── app/                          # Next.js 14 App Router
│   ├── dashboard/               # Main security dashboard
│   ├── admin/                   # Administrative interface
│   ├── training/                # Security training modules
│   ├── email-analyzer/          # Email analysis interface
│   └── url-scanner/             # URL scanning interface
├── backend/                      # FastAPI server
│   ├── models/                  # ML models and training data
│   ├── api/                     # API endpoints
│   └── utils/                   # Utility functions
├── extension/                    # Browser extension
│   ├── manifest.json           # Extension configuration
│   ├── content/                # Content scripts
│   └── background/             # Background service worker
├── components/                   # Reusable UI components
│   ├── charts/                 # Data visualization
│   ├── forms/                  # Input components
│   └── layout/                 # Page layouts
├── services/                     # External services
│   ├── firebase/               # Firebase configuration
│   └── gmail/                  # Gmail API integration
├── lib/                          # Utility libraries
├── tests/                        # Test files
└── public/                       # Static assets
```

## 🔒 Security Features

### Data Protection
- **End-to-end Encryption**: All data transmissions encrypted
- **Secure Storage**: Sensitive data encrypted at rest
- **Access Control**: Role-based permissions
- **Audit Logging**: Comprehensive activity tracking

### Privacy Compliance
- **GDPR Compliant**: Data protection by design
- **Minimal Data Collection**: Only necessary information stored
- **User Consent**: Explicit permission for data processing
- **Data Portability**: Easy export of user data

## 📈 Performance & Scalability

### Optimization Features
- **Caching Strategy**: Redis-based caching for frequently accessed data
- **Database Optimization**: Indexed queries for fast retrieval
- **CDN Integration**: Static assets delivered via CDN
- **Lazy Loading**: Components loaded on-demand

### Scalability Architecture
- **Microservices**: Modular service architecture
- **Load Balancing**: Automatic traffic distribution
- **Auto-scaling**: Dynamic resource allocation
- **Monitoring**: Real-time performance metrics

## 🤝 Contributing Guidelines

### Development Workflow
1. **Fork the Repository**
2. **Create Feature Branch**: `git checkout -b feature/new-feature`
3. **Commit Changes**: `git commit -m 'Add new feature'`
4. **Push to Branch**: `git push origin feature/new-feature`
5. **Open Pull Request**: Detailed description of changes

### Code Standards
- **TypeScript**: Strict type checking enabled
- **ESLint**: Code quality and consistency
- **Prettier**: Automated code formatting
- **Husky**: Pre-commit hooks for quality control

## 📝 API Documentation

### Authentication Endpoints
```typescript
// User authentication
POST /api/auth/login
POST /api/auth/logout
GET /api/auth/profile
```

### Security Analysis Endpoints
```typescript
// Email analysis
POST /api/analyze/email
GET /api/analyze/history

// URL scanning
POST /api/scan/url
GET /api/scan/reports

// UPI fraud detection
POST /api/upi/analyze
GET /api/upi/threats
```

## 🚀 Deployment

### Production Deployment
```bash
# Build for production
npm run build

# Start production server
npm start
```

### Environment Variables
```bash
# Firebase Configuration
FIREBASE_API_KEY=your_api_key
FIREBASE_AUTH_DOMAIN=your_domain
FIREBASE_PROJECT_ID=your_project_id

# Gmail API
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret

# Backend Configuration
BACKEND_URL=https://your-backend-url.com
API_SECRET_KEY=your_secret_key
```

## 🔧 Troubleshooting

### Common Issues

#### Backend Connection Problems
```bash
# Check backend status
curl https://humanfirewall-backend.onrender.com/health

# Verify environment variables
printenv | grep FIREBASE
```

#### Extension Not Loading
1. Ensure Developer mode is enabled
2. Check for JavaScript errors in extension console
3. Verify manifest.json syntax
4. Clear browser cache and reload

#### ML Model Loading Issues
```bash
# Re-download models
cd backend
python download_models.py

# Verify model integrity
python -c "import joblib; print(joblib.load('models/phishing_detector.pkl').n_features_in_)"
```

## 📄 License

This project is licensed under the **ISC License** - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Open Source Community**: For the amazing tools and libraries
- **Security Researchers**: For threat intelligence and patterns
- **Beta Testers**: For valuable feedback and testing
- **Contributors**: For making this project better

## 📞 Support & Contact

### Getting Help
- **Documentation**: [Project Wiki](https://github.com/your-username/humanfirewall/wiki)
- **Issues**: [GitHub Issues](https://github.com/your-username/humanfirewall/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/humanfirewall/discussions)

### Security Reporting
For security vulnerabilities, please email: security@humanfirewall.com

---

**🛡️ Human Firewall - Your Digital Security Guardian**

*Protecting organizations from evolving cyber threats through AI-powered security solutions.*
