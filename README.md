# 🤖 LinkedIn AI Icebreaker Bot

An AI-powered conversational application designed to generate personalized professional icebreakers, extract career insights, and answer questions about LinkedIn profiles using Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), and Gradio.

## 📌 Project Overview

The LinkedIn AI Icebreaker Bot aims to simplify professional networking by transforming profile information into meaningful insights and personalized conversation starters.

The application combines semantic retrieval, prompt engineering, and generative AI to provide context-aware responses through an interactive web interface.

## 🚀 Key Features

- Interactive Gradio web interface
- LinkedIn profile data extraction workflow
- Mock profile data support
- Retrieval-Augmented Generation architecture
- Text chunking and semantic retrieval
- Vector database integration
- Multiple LLM selection
- Context-aware question answering
- Personalized professional icebreaker generation

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| LlamaIndex | RAG orchestration |
| IBM watsonx.ai | LLM and embedding integration |
| IBM Granite | Text generation |
| Meta Llama | Alternative language model |
| Gradio | Interactive web interface |
| Vector Database | Semantic information retrieval |
| Requests | API communication |

## 🧠 System Architecture

```text
LinkedIn Profile / Mock Data
            ↓
      Data Extraction
            ↓
      Data Processing
            ↓
       Text Chunking
            ↓
    Embedding Generation
            ↓
      Vector Database
            ↓
      Semantic Retrieval
            ↓
     Prompt Engineering
            ↓
    Large Language Model
            ↓
   Personalized AI Response
            ↓
      Gradio Interface
```

## 📂 Project Structure

```text
linkedin-ai-icebreaker-bot/
│
├── modules/
│   ├── __init__.py
│   ├── data_extraction.py
│   ├── data_processing.py
│   ├── llm_interface.py
│   └── query_engine.py
│
├── app.py
├── config.py
├── main.py
├── test_config.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

Clone this repository using its GitHub URL and navigate to the project directory.

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

### 3. Activate the virtual environment

macOS / Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the application

Configure the required IBM watsonx.ai credentials and model settings. Never commit private API keys to the repository.

### 6. Launch the application

```bash
python app.py
```

Open the application at:

```text
http://localhost:5000
```

## 💬 Example Use Cases

- Generate professional conversation starters.
- Identify technical skills from profile information.
- Summarize educational and professional backgrounds.
- Prepare for networking conversations.
- Ask context-aware questions about professional profiles.

## 📊 Project Status

- [x] Project environment setup
- [x] Modular application structure
- [x] Gradio interface development
- [x] Local application deployment
- [x] Mock data selection interface
- [ ] Complete profile processing integration
- [ ] End-to-end RAG response validation
- [ ] Production deployment

## 📚 Learning Outcomes

- Understanding Retrieval-Augmented Generation
- Working with Large Language Models
- Implementing prompt engineering techniques
- Understanding embeddings and vector retrieval
- Building modular AI applications
- Developing interactive Gradio interfaces
- Debugging Python dependencies and deployment issues

## 🔮 Future Enhancements

- Complete end-to-end profile processing
- Conversational memory
- Advanced retrieval and reranking
- LLM response evaluation
- FastAPI backend integration
- Docker containerization
- Cloud deployment
- Improved error handling and observability

## 🎓 Acknowledgements

This project was developed as part of an IBM Skills Network guided hands-on learning experience in Generative AI, LlamaIndex, and Retrieval-Augmented Generation.

## 👩‍💻 Author

**Anuksha K**

M.Tech – Data Science  
B.Tech – Artificial Intelligence and Data Science

Interests: Generative AI | LLM Engineering | Agentic AI | Machine Learning

---

⭐ If you find this project useful, consider starring the repository.
