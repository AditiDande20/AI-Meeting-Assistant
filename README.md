# 🤖 AI Meeting Assistant

## 📌 Overview

AI Meeting Assistant is a Python-based practice project application that leverages Artificial Intelligence and Large Language Models (LLMs) to automate meeting transcription and generate meaningful meeting insights.

The application uses **OpenAI Whisper** for speech-to-text transcription and a **Hugging Face language model** for processing meeting transcripts and generating structured outputs.

With IBM watsonx integration, the project explores AI-powered meeting analysis, helping users extract important information from lengthy meeting recordings.

The application simplifies meeting documentation by converting audio recordings into readable transcripts, concise summaries, key discussion points, and actionable tasks.

## ✨ Features

- **Meeting Transcription:** Converts audio recordings into text using OpenAI Whisper.
- **AI-Powered Summarization:** Generates concise summaries of lengthy meeting conversations.
- **Key Points Extraction:** Identifies important topics, decisions, and discussion highlights.
- **Action Items Extraction:** Extracts tasks and follow-up activities mentioned during meetings.
- **Multilingual Support:** Supports transcription and processing of meeting content in multiple languages, subject to the capabilities of the configured models.
- **Automated Meeting Analysis:** Transforms unstructured meeting conversations into structured and easy-to-understand information.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| OpenAI Whisper | Speech-to-text transcription |
| Hugging Face Transformers | LLM integration |
| Meta LLama | Meeting summarization and information extraction |
| IBM watsonx | AI platform integration |
| NLP | Text processing and analysis |
| Gradio | Web UI interface |

## ⚙️ How It Works

The application follows a multi-stage AI processing workflow:

1. **Audio Input:** The user provides a meeting recording through an audio file.
2. **Audio Processing:** The uploaded audio is processed and prepared for transcription.
3. **Speech-to-Text:** OpenAI Whisper converts the meeting audio into a textual transcript.
4. **Text Processing:** The generated transcript is passed for further analysis.
5. **LLM Processing:** The Hugging Face language model processes the transcript using appropriate prompts.
6. **Meeting Summarization:** The application generates a concise summary of the meeting.
7. **Information Extraction:** Important discussion points and action items are identified.
8. **Output:** The processed meeting information is presented in a structured format.

## 🔄 Application Workflow

```text
       Meeting Audio File
               |
               v
        Audio Processing
               |
               v
         OpenAI Whisper
               |
               v
       Meeting Transcript
               |
               v
       Text Preprocessing
               |
               v
        Hugging Face LLM
               |
       +-------+-------+
       |       |       |
       v       v       v
    Summary  Key     Action
             Points  Items
       |       |       |
       +-------+-------+
               |
               v
       Structured Meeting
            Insights
```

## 📸 Screenshots / Demo


<img width="1425" height="723" alt="Screenshot 2026-12-28 at 17 30 37" src="https://github.com/user-attachments/assets/b5885794-4fce-44f2-97bd-c1aa37725698" />
<br/><br/>
<img width="1420" height="720" alt="Screenshot 2026-12-28 at 17 38 26" src="https://github.com/user-attachments/assets/b57ba73f-6ce2-480b-9f11-ef8a3583ea8a" />

👩‍💻 Author

Aditi Dande

If you find this project interesting, feel free to explore the repository and give it a ⭐!
