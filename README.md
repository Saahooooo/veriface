# VeriFace - AI-Powered Deepfake Detection Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![React 18+](https://img.shields.io/badge/react-18+-61DAFB.svg)](https://reactjs.org/)

VeriFace is a comprehensive AI-powered platform that detects deepfakes, AI-generated content, fake audio, and malicious links. The system provides legally usable PDF reports and integrates with the Indian Cyber Crime Portal for easy reporting.

## 🌟 Features

- **Image Deepfake Detection**: Detects if images are Real, AI-Generated, or Deepfake
- **Audio Deepfake Detection**: Identifies synthetic or cloned voice audio
- **URL Security Scanner**: Checks links for phishing and malware
- **QR Code Verification**: Scans QR codes and validates their URLs
- **PDF Report Generation**: Creates legal-ready reports for documentation
- **Detection History Dashboard**: Track all previous analyses
- **Cybercrime Integration**: Direct reporting to Indian Cyber Crime Portal
- **News Aggregation**: Latest news about deepfakes and cybercrime
- **Safety Education**: Guidelines and best practices for internet safety

## 📁 Project Structure

```
veriface/
├── frontend/                 # React + Tailwind CSS frontend
│   ├── src/
│   │   ├── pages/           # Page components
│   │   ├── components/      # Reusable components
│   │   ├── utils/           # API utilities
│   │   └── styles/          # CSS styles
│   ├── package.json
│   └── vite.config.js
│
├── backend/                  # FastAPI backend
│   ├── main.py              # Main API application
│   ├── config.py            # Configuration settings
│   ├── database.py          # Database models
│   ├── ml_utils.py          # ML model loaders
│   ├── pdf_generator.py     # PDF report generator
│   ├── requirements.txt     # Python dependencies
│   └── .env.example         # Environment variables template
│
├── ml_models/               # Machine Learning models
│   ├── train_image_detector.py    # Image model training
│   ├── train_audio_detector.py    # Audio model training
│   ├── train_url_detector.py      # URL model training
│   └── requirements.txt           # ML dependencies
│
├── datasets/                # Training datasets (user-provided)
│   ├── image_dataset/
│   ├── audio_dataset/
│   └── url_dataset.csv
│
├── reports/                 # Generated PDF reports
│
├── DATASET_GUIDE.md        # Dataset download instructions
└── README.md               # This file
```

## 🚀 Quick Start Guide

### Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+** - [Download](https://www.python.org/downloads/)
- **Node.js 16+** - [Download](https://nodejs.org/)
- **Git** - [Download](https://git-scm.com/)

### Step 1: Clone the Repository

```bash
git clone <your-repo-url>
cd veriface
```

### Step 2: Set Up the Machine Learning Models

#### 2.1 Install ML Dependencies

```bash
cd ml_models
pip install -r requirements.txt
```

#### 2.2 Download Datasets

Follow the comprehensive dataset guide:

```bash
cat ../DATASET_GUIDE.md
```

**Quick Summary:**
- **Images**: Download FaceForensics++, Celeb-DF, or DFDC
- **Audio**: Download ASVspoof 2019 or FakeAVCeleb
- **URLs**: Download PhishTank database or Kaggle malicious URL datasets

Organize datasets as specified in `DATASET_GUIDE.md`.

#### 2.3 Train the Models

```bash
# Train image detection model (may take several hours)
python train_image_detector.py

# Train audio detection model
python train_audio_detector.py

# Train URL detection model
python train_url_detector.py
```

**Note**: Training requires significant computational resources. Consider using:
- Google Colab (free GPU): https://colab.research.google.com
- Kaggle Notebooks: https://www.kaggle.com/code
- Local GPU if available

After training, you'll have:
- `image_deepfake_detector.h5`
- `audio_deepfake_detector.h5`
- `url_phishing_detector.joblib`

### Step 3: Set Up the Backend

#### 3.1 Install Backend Dependencies

```bash
cd ../backend
pip install -r requirements.txt
```

#### 3.2 Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your API keys
nano .env
```

**Optional API Keys** (for enhanced features):
- **Google Vision API**: For reverse image search
- **Bing Visual Search API**: Alternative for reverse image search
- **NewsAPI**: For fetching cybercrime news

Get API keys from:
- Google Vision: https://console.cloud.google.com
- Bing: https://portal.azure.com
- NewsAPI: https://newsapi.org

**Note**: The system works without these keys, but some features will be limited.

#### 3.3 Initialize Database

```bash
# This creates the SQLite database
python database.py
```

#### 3.4 Start the Backend Server

```bash
# Development mode (with auto-reload)
python main.py

# Or using uvicorn directly
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The backend API will be available at: `http://localhost:8000`
API documentation: `http://localhost:8000/docs`

### Step 4: Set Up the Frontend

#### 4.1 Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

#### 4.2 Start the Development Server

```bash
npm run dev
```

The frontend will be available at: `http://localhost:3000`

## 🎯 Usage Guide

### 1. Image Detection

1. Navigate to **Image Detection** page
2. Upload an image (JPG, PNG, WEBP, GIF)
3. Click **Analyze Image**
4. View results:
   - Classification: Real, AI-Generated, or Deepfake
   - Confidence score
   - Detailed probability breakdown
5. Download PDF report
6. Report to cybercrime portal if needed

### 2. Audio Detection

1. Navigate to **Audio Detection** page
2. Upload an audio file (WAV, MP3, FLAC)
3. Click **Analyze Audio**
4. View results and download report

### 3. URL Security Check

1. Navigate to **URL Checker** page
2. Enter the URL to check
3. Click **Check URL**
4. View suspicious indicators
5. Download report or report if malicious

### 4. QR Code Scanning

1. Navigate to **QR Scanner** page
2. Upload an image containing a QR code
3. Click **Scan QR Code**
4. System decodes QR and checks the URL
5. View safety assessment

### 5. View Detection History

- Homepage dashboard shows recent detections
- View statistics and trends
- Access previous reports

## 🔧 Configuration

### Backend Configuration (`backend/config.py`)

```python
# Server Settings
HOST = "0.0.0.0"
PORT = 8000

# File Upload Limits
MAX_UPLOAD_SIZE = 50 * 1024 * 1024  # 50 MB

# Model Paths
IMAGE_MODEL_PATH = "../ml_models/image_deepfake_detector.h5"
AUDIO_MODEL_PATH = "../ml_models/audio_deepfake_detector.h5"
URL_MODEL_PATH = "../ml_models/url_phishing_detector.joblib"

# Confidence Thresholds
IMAGE_CONFIDENCE_THRESHOLD = 0.6
AUDIO_CONFIDENCE_THRESHOLD = 0.6
URL_CONFIDENCE_THRESHOLD = 0.5
```

### Frontend Configuration (`frontend/src/utils/api.js`)

```javascript
// Change for production
const API_BASE_URL = 'http://localhost:8000';
```

## 📊 Model Performance

After training on the recommended datasets, expected performance:

| Model | Accuracy | Dataset |
|-------|----------|---------|
| Image Detection | 85-95% | FaceForensics++ |
| Audio Detection | 90-97% | ASVspoof 2019 |
| URL Detection | 95-98% | PhishTank + Kaggle |

**Note**: Actual performance depends on:
- Quality and quantity of training data
- Training epochs and hyperparameters
- Hardware used for training

## 🛠️ Development

### Backend Development

```bash
cd backend

# Run with auto-reload
uvicorn main:app --reload

# Run tests (if you add them)
pytest tests/

# Check code style
flake8 .
```

### Frontend Development

```bash
cd frontend

# Development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

### Adding New Features

1. **New Detection Type**:
   - Add model training script in `ml_models/`
   - Add model loader in `backend/ml_utils.py`
   - Add API endpoint in `backend/main.py`
   - Create frontend page in `frontend/src/pages/`

2. **New API Endpoint**:
   - Add route in `backend/main.py`
   - Add API function in `frontend/src/utils/api.js`
   - Update frontend components

## 🚨 Troubleshooting

### Backend Issues

**Problem**: Models not loading
```bash
# Solution: Check model paths in config.py
# Ensure models are trained and files exist
ls -la ../ml_models/*.h5
ls -la ../ml_models/*.joblib
```

**Problem**: Database errors
```bash
# Solution: Reinitialize database
rm veriface.db
python database.py
```

**Problem**: CORS errors
```bash
# Solution: Check CORS_ORIGINS in config.py
# Ensure frontend URL is included
```

### Frontend Issues

**Problem**: API connection failed
```bash
# Solution: Check backend is running
curl http://localhost:8000/api/health

# Check API_BASE_URL in src/utils/api.js
```

**Problem**: Build errors
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### ML Training Issues

**Problem**: Out of memory
```bash
# Solution: Reduce batch size or use smaller dataset
# Edit batch_size parameter in training scripts
```

**Problem**: Training too slow
```bash
# Solution: Use GPU acceleration
# Google Colab: Upload scripts and run there
# Or reduce epochs/dataset size for testing
```

## 📦 Deployment

### Backend Deployment

**Option 1: Heroku**
```bash
# Create Procfile
echo "web: uvicorn main:app --host 0.0.0.0 --port \$PORT" > Procfile

# Deploy
heroku create veriface-api
git push heroku main
```

**Option 2: AWS EC2**
```bash
# Install dependencies
pip install -r requirements.txt

# Run with gunicorn
gunicorn main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

**Option 3: Docker**
```bash
# Create Dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

# Build and run
docker build -t veriface-backend .
docker run -p 8000:8000 veriface-backend
```

### Frontend Deployment

**Option 1: Vercel**
```bash
npm install -g vercel
vercel deploy
```

**Option 2: Netlify**
```bash
npm run build
# Drag and drop dist/ folder to Netlify
```

**Option 3: GitHub Pages**
```bash
npm run build
# Deploy dist/ folder to gh-pages branch
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **FaceForensics++**: For providing deepfake datasets
- **ASVspoof**: For audio deepfake datasets
- **PhishTank**: For phishing URL data
- **Indian Cyber Crime Portal**: For cybercrime reporting integration
- **TensorFlow & Keras**: ML frameworks
- **FastAPI**: Backend framework
- **React**: Frontend framework

## 📞 Support

For questions, issues, or suggestions:

- Create an issue on GitHub
- Email: support@veriface.com
- Documentation: See `DATASET_GUIDE.md` for dataset help

## ⚖️ Legal Disclaimer

This tool is provided for educational and protective purposes. While our AI models employ state-of-the-art detection techniques, no system is 100% accurate. Results should be used as supplementary evidence and verified with additional methods when used in legal proceedings. Always consult with qualified legal professionals for legal matters.

## 🔐 Security & Privacy

- All uploaded files are processed locally and deleted after analysis
- Reports are stored securely with unique IDs
- No personal data is collected without consent
- API keys are stored securely in environment variables
- All communications should use HTTPS in production

## 📈 Roadmap

- [ ] Video deepfake detection
- [ ] Real-time webcam analysis
- [ ] Mobile app (iOS/Android)
- [ ] Advanced reverse image search
- [ ] Multi-language support
- [ ] Blockchain verification
- [ ] API rate limiting and authentication
- [ ] Advanced analytics dashboard
- [ ] Batch processing support
- [ ] Integration with more reporting systems

---

**Built with ❤️ for a safer digital world**

*Last Updated: February 2024*
#   V e r i F a c e _ F i n a l  
 #   v e r i f a c e  
 