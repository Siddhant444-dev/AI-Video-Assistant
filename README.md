# 🎬 AI Video Assistant (Meeting Intelligence)

AI Video Assistant is a powerful, local-first meeting intelligence application that transcribes, summarizes, and extracts key insights (action items, decisions, open questions) from YouTube videos or local audio/video files. It also builds a local RAG (Retrieval-Augmented Generation) pipeline allowing you to chat directly with your meetings.

The application comes with both a **sleek, modern Streamlit Web Dashboard** (featuring glassmorphism, animated grids, live pipeline tracking, and interactive chat bubbles) and a **Command-Line Interface (CLI)**.

---

## 🚀 Features

- **Multi-Source Ingestion**: Process YouTube URLs directly or upload local video/audio files (MP4, WAV, MP3, etc.).
- **Automatic Audio Processing**: Converts incoming files to 16kHz mono WAV format and chunks long audio for reliable transcription.
- **Dual-Engine Transcription**:
  - **English**: Uses local OpenAI Whisper models (`small` by default, configurable).
  - **Hinglish (Hindi + English)**: Uses the Sarvam AI API to transcribe and translate Hindi/Hinglish speech directly to English.
- **AI-Powered Meeting Analytics** (via Mistral AI):
  - Generates meeting titles.
  - Generates bulleted summaries (using map-reduce summation for long meetings).
  - Extracts **Action Items** (Task, Owner, Deadline).
  - Extracts **Key Decisions**.
  - Extracts **Open/Unresolved Questions**.
- **Interactive Chat (RAG)**: Chunk transcripts and index them into a local `ChromaDB` vector store using HuggingFace sentence embeddings (`all-MiniLM-L6-v2`) to query your meeting transcript interactively.

---

## 🛠️ Prerequisites

Before installing the project, make sure you have:
1. **Python**: Version 3.10 or higher is recommended.
2. **FFmpeg**: The system relies on FFmpeg for audio acquisition and conversion.
   - **Windows**: Install via [Chocolatey](https://chocolatey.org/) (`choco install ffmpeg`) or download the binaries from the official site and add them to your system `PATH`.
   - **macOS**: Install via Homebrew (`brew install ffmpeg`).
   - **Linux**: Install via apt (`sudo apt install ffmpeg`).

---

## 📥 Installation & Setup

1. **Clone the Repository** (or navigate to the project directory):
   ```bash
   cd AI-Video-Assistant--main
   ```

2. **Create and Activate a Virtual Environment**:
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r Requirements.txt
   ```

---

## ⚙️ Configuration

Create a `.env` file in the root directory and define the following environment variables:

```env
# Required for RAG, Summary, and Extraction
MISTRAL_API_KEY=your_mistral_api_key_here

# Required ONLY if using Hinglish transcription
SARVAM_API_KEY=your_sarvam_api_key_here

# Optional: Configure Whisper model size ("tiny", "base", "small", "medium", "large")
WHISPER_MODEL=small

# Optional: Configure Sarvam STT model version
SARVAM_STT_MODEL=saaras:v2.5
```

---

## 🖥️ Usage

### 1. Run the Web App (Streamlit)
To start the interactive, visual web dashboard:
```bash
streamlit run app.py
```
Open your browser and navigate to the local address provided (usually `http://localhost:8501`).

### 2. Run the CLI Tool
To run the assistant directly in your terminal:
```bash
python main.py
```
Follow the interactive prompts to enter a YouTube URL/file path, choose the language, view the results, and chat with your meeting.

### 3. Run the Test Script
A pre-configured test script is available to verify your installation and API credentials:
```bash
python test.py
```

---

## 📁 Project Structure

```text
├── core/
│   ├── extractor.py       # LLM chains for action items, decisions, and questions
│   ├── rag_engine.py      # Core RAG pipeline builder and query handler
│   ├── summarizer.py      # Map-Reduce summarization and title generation
│   ├── transcriber.py     # Local Whisper and Sarvam AI transcription routing
│   └── vector_store.py    # Local Chroma DB and HuggingFace embedding setup
├── utils/
│   └── audio_processor.py # YouTube downloader (yt-dlp) and WAV conversion/chunking
├── app.py                 # Streamlit web application (UI & logic)
├── main.py                # Command-Line Interface (CLI) entrypoint
├── test.py                # Setup test script
├── Requirements.txt       # Python dependencies list
└── .env                   # Environment secrets (User created)
```

---

## 📝 License
This project is licensed under the MIT License.
