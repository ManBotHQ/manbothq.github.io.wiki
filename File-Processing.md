ManBot can process file attachments directly without any cloud services. All processing runs 100% locally on your machine.

## Supported Media Types

| Type | Technology | Description |
|---|---|---|
| **Images** | `glm-ocr:q8_0` | Local OCR and visual description using Ollama vision-capable models. |
| **Audio** | `OpenAI Whisper` | Local speech-to-text. Supports voice notes and audio files. |
| **Documents** | `Local ingestion` | Reads `.txt`, `.md`, `.json`, `.pdf`, etc. |

## How it Works

1. **Upload**: User sends a file via Telegram (as a photo or document).
2. **Download**: Orchestrator downloads the file to `data/uploads/`.
3. **Dispatch**: The `file-processor` service identifies the type.
4. **Processing**:
    - **Images**: Passed to Ollama with a specialized OCR prompt.
    - **Audio**: Converted to WAV via `ffmpeg` and transcribed using the local Whisper model.
    - **Text**: Read directly. Short files are inlined; long files are chunked and summarized.
5. **RAG Integration**: Extracted content/summaries are indexed in the RAG service for semantic retrieval in downstream tasks.

## Setup Requirements

- **Vision Model**: Run `ollama pull glm-ocr:q8_0` to enable image processing.
- **Audio Model**: The Whisper model (~75MB) is downloaded automatically on first use.