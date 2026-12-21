# AI-Teacher-Gamification-Studio
# 🧠 AI Teacher & Gamification Studio (Cloud RAG + Self-Correcting Agent)

An advanced, end-to-end AI engineering system built with **Python**, **Google Gemini API**, **ChromaDB**, and **Gradio**. It connects directly to a teacher's **Google Drive** repository, indexes educational resources into a persistent vector database, and deploys a **self-correcting AI agent** to generate interactive web games and source-cited assessments.

## 🏗️ Architecture & Versions
- **`01_instant_pdf_studio.ipynb` (MVP):** Instant multi-PDF processor for quick on-the-fly game and quiz generation.
- **`02_gdrive_rag_agent_studio.ipynb` (Enterprise Cloud RAG + Agent):** Full-scale system featuring persistent vector storage and autonomous code validation.

## 🚀 Key Engineering Features
- **Persistent Cloud RAG (`Google Drive` + `ChromaDB`):** Automatically ingests PDFs from Google Drive, generates embeddings (`text-embedding-004`), and stores them persistently to avoid redundant API calls.
- **Self-Correcting AI Agent (Reflection Pattern):** Generates playable `HTML/CSS/JS` educational games and uses a programmatic validation tool (`validate_game_code`) in a retry loop to detect and fix UI/logic errors before rendering.
- **Dynamic UI Rendering:** Embeds live, interactive mini-games directly inside the Gradio interface using sandboxed `<iframe>` components.
- **Strict Source Attribution:** Cites exact file names and page numbers for all generated assessments and lesson plans.

## 🛠️ Tech Stack
- **Language:** Python 3
- **LLM & Embeddings:** `google-genai` (`gemini-2.5-flash`, `text-embedding-004`)
- **Vector Database:** `ChromaDB` (PersistentClient)
- **Cloud & Document Parsing:** Google Drive API (`google.colab.drive`), `pypdf`
- **Frontend UI:** `Gradio`
