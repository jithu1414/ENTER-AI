# SYNORA AI – Your Intelligent AI Workspace

SYNORA AI is an AI-powered workspace designed to bring intelligent assistance and productivity tools together in one unified platform. It provides a clean interface where users can interact with local AI models, get coding assistance, work with documents, and access multiple AI-powered tools.

The platform integrates **Ollama** to run local Large Language Models (LLMs), allowing users to interact with AI directly through their own system.

---

## Key Features

- **AI Chat:** Chat with locally running AI models using Ollama.
- **Model Selection:** Select an available Ollama model for conversations.
- **Voice Assistant:** Voice-based interaction through the chat interface.
- **Code Assistant:** Get help with writing, understanding, and debugging code.
- **Document Workspace:** Upload and work with documents.
- **Image Generation:** Access the image generation workspace.
- **AI Tools:** A central place for additional AI-powered utilities.
- **Chat History:** Access previous conversations.
- **Personal Workspace:** A dedicated area for personal productivity.

## Technology Stack

- **Frontend:** React.js, TypeScript, Vite, CSS
- **Backend:** Node.js, Express.js
- **AI Integration:** Ollama, Large Language Models (LLMs)
- **Local AI Model:** Llama 3.2 (3B)
- **Database:** SQLite
- **Version Control:** Git and GitHub
- **Development Environment:** Visual Studio Code

---

## Project Architecture

SYNORA AI follows a frontend–backend architecture.

1. The React frontend provides the user interface.
2. The Express backend handles API requests.
3. The backend communicates with the Ollama service.
4. Ollama processes user prompts using the selected local model.
5. The AI response is returned to the frontend and displayed in the chat interface.

### Architecture Flow

```text
             USER
               |
               v
       REACT FRONTEND
          (Vite)
               |
               v
       EXPRESS BACKEND
          (Node.js)
               |
               v
          OLLAMA API
               |
               v
        LOCAL AI MODEL
          (Llama 3.2)
               |
               v
        AI RESPONSE
               |
               v
       REACT CHAT UI
```

---

## Repository Structure

```text
SYNORA-AI/
|
├── backend/
│   ├── node_modules/
│   ├── server.js
│   ├── storage.js
│   ├── enter-ai.sqlite
│   ├── package.json
│   └── .env
│
├── web/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   ├── SplashPage.tsx
│   │   ├── SplashPage.css
│   │   └── main.tsx
│   ├── package.json
│   └── index.html
│
├── .gitignore
└── README.md
```

*Note: This is a simplified representation of the project structure. Update it if your actual folders or files differ.*

---

## Getting Started

### Prerequisites

Make sure the following software is installed:

- Node.js and npm
- Ollama
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SYNORA-AI
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Start the backend:

```bash
node server.js
```

The backend runs at:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal:

```bash
cd web
npm install
npm run dev
```

Open the frontend in your browser:

```text
http://localhost:5173
```

### 4. Ollama Setup

Install Ollama from:

https://ollama.com/

Download the local AI model:

```bash
ollama pull llama3.2:3b
```

Run the model:

```bash
ollama run llama3.2:3b
```

Check available models:

```bash
ollama list
```

Ollama API:

```text
http://localhost:11434
```

---

## Running the Application

Make sure these three services are running:

| Service | Command | Address |
|---|---|---|
| Frontend | `npm run dev` | `localhost:5173` |
| Backend | `node server.js` | `localhost:5000` |
| Ollama | `ollama serve` | `localhost:11434` |

---

## Future Enhancements

- Advanced AI agent integration
- Improved voice interaction
- More local LLM support
- Enhanced document processing
- AI-powered workflow automation
- Additional productivity tools

---

## Project Goal

The goal of SYNORA AI is to create a unified intelligent workspace where users can access AI assistance, coding support, document tools, and other productivity features through one platform.

**SYNORA AI – One Workspace. Multiple AI Possibilities.**

---

## Author

**Jithesh**

AI / Machine Learning Enthusiast

GitHub: https://github.com/jithesh1414

