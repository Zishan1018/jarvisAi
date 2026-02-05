# Jarvis AI Assistant 🤖

Jarvis AI is a **Python-based voice assistant** that listens to user commands, responds using speech, and performs basic automated tasks.  
The assistant runs **locally** and uses **Ollama** for AI responses instead of cloud-based APIs.

---

## Features
- Voice-based interaction using microphone
- Text-to-speech responses
- Wake word detection ("Jarvis")
- Command listening and processing
- Local AI response generation using Ollama
- Can open websites and perform basic automation tasks

---

## Tech Stack
- Python
- SpeechRecognition
- pyttsx3 (Text-to-Speech)
- Ollama (Local LLM)
- Webbrowser module

> ⚠️ No paid or cloud APIs were used. The AI runs fully on the local machine.

---

## Project Structure
JarvisAI/
│── Main.py # Main execution file
│── OpenAi.py # Handles AI response logic using Ollama
│── MusicLibrary.py # Music-related commands
│── test.py # Testing file

---

## How It Works
1. The assistant listens for voice input through the microphone.
2. Once the wake word **"Jarvis"** is detected, it waits for commands.
3. Commands are processed and:
   - Executed locally (automation / browser actions), or
   - Sent to Ollama for AI-generated responses.
4. The assistant replies using text-to-speech.

---

## What I Learned
- Python project structuring
- Voice recognition and audio processing
- Text-to-speech integration
- Working with local LLMs using Ollama
- Error handling and automation logic

---

## Future Improvements
- Add more system-level automation
- Improve command understanding
- Add GUI interface
- Optimize response speed

---

## Note
This project was built as part of my Python learning journey and helped me understand how **AI + automation** can be combined in real-world applications.

---

⭐ If you find this project interesting, feel free to explore the code!
