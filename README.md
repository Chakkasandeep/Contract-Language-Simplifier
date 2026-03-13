---
title: Contract Language Simplifier
emoji: 📄
colorFrom: blue
colorTo: green
sdk: docker
pinned: false
license: mit
short_description: AI tool that simplifies legal contract language
---

# Contract Language Simplifier

> **An AI-powered application that transforms complex, jargon-heavy legal documents into plain, easy-to-understand English.**

This application allows users to upload legal text, analyze its complexity, highlight difficult legal terms, and translate it into accessible language using advanced NLP models.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.12+, Flask 3.0.0, Flask-CORS, Flask-Session |
| **AI / NLP** | HuggingFace Transformers (FLAN-T5), PyTorch, SpaCy, NLTK |
| **Readability Analysis** | Textstat (Flesch-Kincaid, Gunning Fog) |
| **Database** | MongoDB (Local / Atlas) via PyMongo |
| **Authentication** | bcrypt, Flask Sessions |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript, Inter font |

---

## ✨ Core Features

### 🔵 User Management & Dashboard
- **Authentication**: Secure signup and login with password hashing and session management.
- **Document Dashboard**: A dedicated space for users to view, manage, and process their uploaded legal documents.

### 🔵 NLP & Readability Analysis
- **Text Preprocessing**: Automated cleaning, sentence segmentation (SpaCy), and tokenization (NLTK) of legal text.
- **Readability Scoring**: Calculation of Flesch-Kincaid Grade Level & Gunning Fog Index to objectively measure text difficulty.
- **Complexity Heatmap**: A visual, color-coded difficulty map applied directly to the original text.

### 🔵 AI-Powered Simplification
- **Text Simplification (FLAN-T5)**: Our fine-tuned AI rewrites intricate legal clauses into plain English.
- **Adjustable Intensity**: An interactive slider dynamically controls the simplification strength.
- **Multi-Level Modes**: Choose between **Basic** (preserves structure), **Intermediate** (translates jargon), and **Advanced** (maximum simplification).
- **Hybrid Summarization**: Extracts key points generating an AI abstract combined with extractive NLP fallback.

### 🔵 Key Term Highlighting & Legal Glossary
- **Term Detection**: Automatically identifies over 80 common legal terms in the uploaded text.
- **Interactive Tooltips**: Hover over highlighted terms to see plain-English definitions instantly.
- **Searchable Glossary**: A collapsible panel featuring a live search filter to look up definitions manually. 

### 🟢 Admin Dashboard
The first registered user is automatically granted an Admin role. The dashboard at `/admin` offers:
- **Overview**: System statistics, simplification logs, mode breakdown charts, and a 7-day activity graph.
- **Document Review**: Administrators can manually review AI generations and save corrected simplified text for continuous improvement.
- **Glossary Management**: Add, update, or delete custom legal terms and definitions to continuously expand the app's highlighted vocabulary. 

---

## 🚀 Setup Instructions

### Prerequisites
- Python 3.8+
- MongoDB running locally or a MongoDB Atlas account

### 1. Clone the Repository
```bash
git clone https://github.com/Chakkasandeep/Contract-Language-Simplifier.git
cd Contract-Language-Simplifier
```

### 2. Create a Virtual Environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
python -m nltk.downloader punkt punkt_tab stopwords
```

### 4. Configure Environment Variables
Create a `.env` file in the project's root directory:
```env
SECRET_KEY=your_secret_key_here
MONGODB_URI=mongodb://localhost:27017/contract_simplifier
```

### 5. Run the Application
```bash
python app.py
```
Open your browser and navigate to **http://localhost:8000** (or the port specified in console output).

---

## 📋 API Overview

### Documents & AI Actions
- `POST /api/upload`: Upload a document (text or `.txt` file).
- `GET /document/<doc_id>`: View document with highlighting and simplification tools.
- `POST /simplify/<doc_id>`: Request AI simplification.
- `POST /summarize/<doc_id>`: Generate a summary of the document.
- `POST /api/analyze`: Readability scores & complexity analysis.
- `POST /api/highlight_terms`: Detect legal terms in provided text.

### Admin Tools (Admin Only)
- `GET /api/admin/stats`: Aggregated global usage statistics.
- `GET /api/admin/requests`: Paginated logs of simplification behaviors.
- `POST /api/admin/document/<id>/correct`: Save human-corrected text over the AI output.
- `POST /api/setup-admin`: One-time automated route to elevate the first user to standard Administrator. 

---

## 📸 Project Structure

```text
contract-language-simplifier/
├── app.py                     # Main Flask routing logic
├── models.py                  # Pymongo Data Models
├── requirements.txt           
├── .env                       # Environment setup variables
├── nlp/
│   ├── model.py               # FLAN-T5 AI inference module
│   ├── legal_terms.py         # Legal Glossary and term matching logic
│   ├── readability.py         # Readability Index calculators
│   ├── preprocessing.py       # Spacy/NLTK tokenizers 
│   └── chunking.py            
├── templates/                 # Jinja HTML UI Views
└── static/                    # Custom CSS Styles and JS Client Logic
```
