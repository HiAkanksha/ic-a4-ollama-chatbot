# A4 — Ollama Chatbot (`a4_ollama_chatbot.ipynb`)

This repository contains a **Google Colab** notebook that builds a **multi-turn conversational chatbot** using **[Ollama](https://ollama.com/)** and the open-weight model **`llama3.2:3b`** (Llama 3.2 3B). The bot keeps full **conversation history** across turns, uses a **system prompt** for a consistent persona (“Luma”), and exposes a simple **terminal-style chat loop** with `quit`, `reset`, and `history` commands.

---

## What the notebook does

1. **Prepares the Colab VM** — Installs `zstd` (needed by Ollama’s installer on Colab), then installs Ollama.
2. **Runs the Ollama server** — Starts `ollama serve` in the background so the API is available on `127.0.0.1:11434`.
3. **Pulls the model** — Downloads `llama3.2:3b` from Ollama’s registry (roughly ~2 GB; timing depends on network).
4. **Installs the Python client** — `pip install ollama` for a clean API instead of raw HTTP.
5. **Sanity check** — Sends a single test `ollama.chat()` call.
6. **Implements the chatbot** — Maintains a `conversation_history` list; each turn sends **system prompt + full history** to the model so context is preserved.
7. **Interactive loop** — Uses `input()` for a REPL-style session with `quit` / `exit` / `bye`, `reset`, and `history`.

---

## How to run it on Google Colab

1. **Open the notebook in Colab**  
   Upload `a4_ollama_chatbot.ipynb` to Google Drive and open it with Colab, or upload it directly from the Colab **File → Upload notebook** flow.

2. **Use a standard runtime**  
   The notebook is written for a **Linux** Colab backend (the default). GPU is optional; the model can run on **CPU** in Colab (slower but sufficient for the assignment). If you enable a GPU runtime, behavior may vary; the notebook’s Ollama install path targets the typical Colab Linux environment.

3. **Run cells in order**  
   Either use **Runtime → Run all**, or run from top to bottom:
   - Install `zstd` and Ollama  
   - Start the server  
   - Pull `llama3.2:3b`  
   - Install `ollama` (Python)  
   - Run the test cell  
   - Define `chat_with_bot` / `reset_conversation`  
   - Run the **interactive chat** cell  

4. **Chat in the notebook**  
   The last loop uses `input("You: ")`. Type messages in the prompt that appears under that cell’s output. Use **`quit`** (or `exit` / `bye`) to leave the loop.

5. **Session limits**  
   Colab **disconnects** after idle timeouts and **clears the VM** on new sessions. After a restart you must re-run the setup cells (install Ollama, start server, pull model, etc.). The model pull is **per session** unless Ollama’s cache survives on that backend (do not rely on it for grading—re-run if unsure).

---

## Requirements

| Requirement | Notes |
|-------------|--------|
| **Google Colab** | Free or paid; needs outbound network for Ollama install and model pull. |
| **Disk space** | Allow roughly **2+ GB** for `llama3.2:3b` weights plus Ollama binaries. |
| **Time** | First run: several minutes for install + download; subsequent messages depend on CPU/GPU. |
| **Python packages** | `ollama` (installed in-notebook via `pip`). |
| **System packages** | `zstd` (installed in-notebook via `apt-get`). |

No local machine install is required if you run entirely inside Colab.

---

## Assignment context

This notebook supports **Assignment 4 (A4) — Local LLM Chatbot**. The goal is to:

- Run a **local** inference stack (**Ollama**) inside the notebook environment instead of calling a hosted-only API for the core demo.
- Use a **specified open model** (**Llama 3.2 3B** as `llama3.2:3b`).
- Demonstrate **multi-turn dialogue** by passing **full message history** (plus an optional **system** message) into each `ollama.chat()` call.
- Implement a small **interactive UX** (input loop and basic commands) suitable for demonstration and submission.

Check your course syllabus or rubric for exact deliverables (e.g., screenshots, write-up, or submission format).

---

## Files

| File | Description |
|------|-------------|
| `a4_ollama_chatbot.ipynb` | Main Colab notebook (install, server, model, chatbot). |
