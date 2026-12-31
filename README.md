# Document_QA_App
# 📄 Document-based Question Answering System (Offline GenAI)

This is a Question Answering system that lets you upload PDFs or Word files and ask questions based on them — using LLaMA 3 locally (via Ollama). No OpenAI key needed.

## ✅ Features

- Upload PDF or Word (.docx)
- Works offline using LLaMA 3 + Ollama
- Gives answers from inside your document
- Built with Streamlit + LangChain + FAISS

## ▶️ How to run

You need Python and [Ollama](https://ollama.com) installed.

```bash
git clone https://github.com/naishadhvytla/Document_QA_App.git
cd Document_QA_App
ollama pull llama3
pip install -r requirements.txt
streamlit run app.py
```

Then upload a PDF or Word file and ask a question about it.
