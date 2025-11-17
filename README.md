# HawkEye

An AI-powered memory assistant iOS app designed for Alzheimer's patients. Continuously captures video, recognizes faces, and stores searchable memories to help users recall people and past events.

## Features

- **Real-time Facial Recognition**: Identifies known people using face_recognition library
- **Voice-Activated Queries**: Trigger word "hawkeye" activates natural language questions
- **Semantic Memory Search**: ChromaDB vector database enables "where did I leave my keys?" style queries
- **Continuous Video Analysis**: Ollama LLM (Gemma 3:4b) processes frames every 2 seconds

## Architecture

### iOS App (Swift)
- **MVVM Pattern**: Clean separation between UI and business logic
- **Services**: Camera, Speech Recognition, WebSocket, Location
- **Real-time Streaming**: WebSocket connection sends 30 frames/min to backend

### Python Backend (FastAPI)
- **Face Recognition**: Compares detected faces against known_faces/ directory
- **LLM Vision Analysis**: Ollama processes images and generates descriptions
- **Memory System**: ChromaDB stores memories with semantic embeddings
- **Agentic Evolution**: LLM automatically links related memories

## Tech Stack

**Frontend:**
- Swift, SwiftUI
- Speech Recognition
- WebSocket for real-time communication

**Backend:**
- Python, FastAPI, WebSocket
- Ollama (Gemma 3:4b) for vision analysis
- ChromaDB for vector storage
- face_recognition (dlib) for facial recognition

## Usage
1. **Connect**: App auto-connects on launch
2. **Passive Monitoring**: Processes 30 frames/min automatically
3. **Voice Query**: Say "hawkeye" → ask question → get AI response
4. **Face Recognition**: Toggle on for continuous face detection
5. **Manual Query**: Tap "Who is this?" for immediate face recognition


## Team
Built during HackUmass - 48 hours

