# RAG Based Application

A Retrieval-Augmented Generation (RAG) application using Streamlit, LangChain, OpenAI, and Qdrant. Upload a PDF, index its content, and ask questions to get concise, context-based answers.

## Features

- Upload and process PDF documents.
- Store and retrieve document embeddings with Qdrant.
- Ask questions and get short, context-aware answers.
- Uses OpenAI for language understanding.

## Requirements

- Python 3.10+
- See `requirement.txt` for dependencies.

## Setup

1. **Clone the repository** and navigate to the project folder.

2. **(Recommended) Create and activate a virtual environment:**
   ```sh
   python -m venv venv
   venv\Scripts\activate
   ```
   *(On macOS/Linux, use `source venv/bin/activate` instead.)*

3. **Install dependencies:**
   ```sh
   pip install -r requirement.txt
   ```

4. **Configure environment variables:**
   - Copy `env.example` to `.env`:
     ```sh
     copy env.example .env
     ```
   - Fill in your OpenAI and Qdrant credentials in `.env`.

5. **Run the application:**
   ```sh
   streamlit run main.py
   ```

## Usage

- Open the Streamlit app in your browser.
- Upload a PDF file.
- Ask questions about the PDF content.

## File Structure

- `main.py` — Main Streamlit app.
- `requirement.txt` — Python dependencies.
- `env.example` — Example for environment variables.
- `uploads/` — Uploaded PDF files.

## License

For educational purposes