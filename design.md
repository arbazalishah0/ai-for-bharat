VisualMind AI – System Design Document

1. System Architecture Overview
VisualMind AI follows a client-server architecture consisting of three main components:
- Frontend (User Interface)
- Backend (AI Processing Server)
- External AI API (OpenAI)

The system is designed to provide conversational learning combined with visual understanding using step-by-step explanations and mind maps.

--------------------------------------------------

2. High-Level Architecture

User sends a query through the web interface.
The request is sent to the FastAPI backend.
The backend communicates with the OpenAI API.
The AI-generated response is processed.
Structured data is returned to the frontend.
The frontend displays the explanation and mind map.

Flow:
User → Frontend → Backend → OpenAI API
User ← Frontend ← Backend ← OpenAI API

--------------------------------------------------

3. Component Design

3.1 Frontend
The frontend is responsible for user interaction and visualization.

Responsibilities:
- Accept user questions
- Display AI-generated explanations
- Show step-by-step mind maps
- Provide a clean ChatGPT-like UI

Technologies Used:
- HTML for structure
- CSS for styling
- JavaScript for API communication

--------------------------------------------------

3.2 Backend
The backend acts as the core logic layer.

Responsibilities:
- Receive user queries
- Create prompts for the AI model
- Call the OpenAI API
- Structure responses into explanations and mind maps
- Send processed data to frontend

Technologies Used:
- Python
- FastAPI
- Uvicorn server

--------------------------------------------------

3.3 AI Engine
The AI engine uses a large language model to generate explanations.

Responsibilities:
- Generate human-like responses
- Simplify complex concepts
- Provide step-by-step learning flow
- Support both technical and non-technical topics

Technology Used:
- OpenAI GPT model

--------------------------------------------------

4. Data Flow Design

Step 1: User enters a question in the frontend.
Step 2: Frontend sends the query to the backend API.
Step 3: Backend sends a structured prompt to OpenAI.
Step 4: OpenAI returns the AI-generated response.
Step 5: Backend formats the response into explanation and mind map.
Step 6: Frontend displays the output visually.

--------------------------------------------------

5. Folder Structure Design

VisualMindAI
|
|-- backend
|   |-- main.py
|   |-- requirements.txt
|
|-- frontend
|   |-- index.html
|   |-- style.css
|   |-- script.js
|
|-- README.md

--------------------------------------------------

6. API Des
