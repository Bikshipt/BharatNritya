# Bharatiya Natya Mudra Recognition System

An AI-powered web application for recognizing and classifying mudras (hand gestures) from Indian classical dance forms using machine learning.

## Features

- **Image Upload & Analysis**: Upload images of hand gestures or dance poses
- **Mudra Recognition**: AI-powered identification of classical dance mudras
- **Comprehensive Library**: Browse detailed information about various mudras
- **Multiple Dance Forms**: Support for Bharatanatyam, Kathak, Odissi, Kuchipudi, Mohiniyattam, Manipuri, and Sattriya
- **Confidence Scores**: Get detailed confidence metrics for predictions
- **Modern UI**: Responsive React frontend with Material-UI components

## Technology Stack

### Backend
- **FastAPI** - Modern Python web framework
- **TensorFlow** - Machine learning model
- **OpenCV** - Computer vision processing
- **MediaPipe** - Hand detection and landmark extraction
- **SQLite/PostgreSQL** - Database storage

### Frontend
- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **Material-UI** - React component library
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- Git

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Create virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the backend server:**
   ```bash
   python -m app.main
   ```
   
   The API will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment file:**
   ```bash
   cp env.example .env
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```
   
   The frontend will be available at `http://localhost:3000`

## API Endpoints

### Health Check
```
GET /api/health
```

### List Mudras
```
GET /api/mudras?dance_form=Bharatanatyam&category=Asamyuta
```

### Get Mudra Details
```
GET /api/mudras/{mudra_id}
```

### Upload & Predict
```
POST /api/upload
Content-Type: multipart/form-data
Body: image file (max 10MB)
```

## Project Structure

```
bharatnritya/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI application
│   │   ├── database.py          # Database models
│   │   ├── mock_data.py         # Sample mudra data
│   │   └── ml/
│   │       ├── __init__.py
│   │       └── inference.py     # ML prediction logic
│   ├── requirements.txt
│   ├── Dockerfile
│   └── render.yaml             # Render.com deployment
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Upload.jsx
│   │   │   ├── MudraLibrary.jsx
│   │   │   └── About.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json            # Vercel deployment
└── README.md
```

## Development

### Backend Development
- The FastAPI server includes automatic API documentation at `/docs`
- Mock ML predictions are currently implemented
- Replace `ml/inference.py` with actual trained model for production

### Frontend Development
- Hot reload enabled with Vite
- Material-UI components for consistent design
- Responsive design for mobile and desktop

## Deployment

### Backend (Render.com)
1. Connect your GitHub repository to Render
2. Create a new Web Service
3. Use the provided `render.yaml` configuration
4. Set environment variables for production

### Frontend (Vercel)
1. Connect your GitHub repository to Vercel
2. Set build command: `npm run build`
3. Set output directory: `dist`
4. Update `vercel.json` with your backend URL

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Indian classical dance forms and their rich heritage
- Open source machine learning libraries
- The classical dance community for inspiration

## Future Enhancements

- [ ] Real-time video mudra recognition
- [ ] 3D hand pose estimation
- [ ] Mobile app development
- [ ] Multi-language support
- [ ] Social features and user accounts
- [ ] Advanced learning modules

## Support

For questions or support, please open an issue on GitHub or contact the development team.
"# BharatNritya" 
