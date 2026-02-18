# 🚀 RAGWorks - Production-Ready RAG System

A powerful **Retrieval-Augmented Generation (RAG)** system built with FastAPI, supporting multiple vector databases and AI-powered answer generation.

![Python](https://img.shields.io/badge/python-v3.9+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.112+-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## ✨ Features

- 🎯 **Dual Vector Store Support**: ChromaDB (local) and Pinecone (production)
- 📄 **Multi-Format Ingestion**: PDF files and web URLs
- 🤖 **AI-Enhanced Answers**: OpenAI integration for synthesized responses
- 🔍 **Semantic Search**: Advanced embedding-based retrieval
- ⚡ **Fast API**: RESTful endpoints with automatic documentation
- 🔧 **Environment-Based Config**: Easy deployment across environments
- 📊 **Comprehensive Logging**: Detailed operation tracking

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Data Sources  │ -> │   RAG Pipeline   │ -> │  Answer Engine  │
│                 │    │                  │    │                 │
│ • PDF Files     │    │ • Text Chunking  │    │ • OpenAI GPT    │
│ • Web URLs      │    │ • Embeddings     │    │ • Best Context  │
│ • Documents     │    │ • Vector Search  │    │ • Fallback      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 🚀 Quick Start

### 1. **Installation**
```bash
# Clone the repository
git clone <your-repo-url>
cd Project2-RAG

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. **Configuration**
```bash
# Copy environment template
cp .env.example .env

# Edit .env with your API keys
# PINECONE_API_KEY=your_key_here
# OPENAI_API_KEY=your_key_here (optional)
```

### 3. **Launch**
```bash
python -m src.main
```

Visit **http://localhost:8000/docs** for interactive API documentation! 🎉

## 📚 API Endpoints

| Endpoint | Method | Description | Example |
|----------|--------|-------------|---------|
| `/health` | GET | System status | `GET /health` |
| `/ingest/pdf` | POST | Upload PDF files | Upload via form |
| `/ingest/url` | POST | Scrape web content | `POST /ingest/url` |
| `/query` | GET | Ask questions | `GET /query?q=what is AI` |

### 🔍 Query Modes

- **Enhanced Mode** (`raw=false`): Single AI-generated answer
- **Raw Mode** (`raw=true`): Multiple context chunks

## ⚙️ Configuration Options

### Vector Stores

| Backend | Use Case | Setup |
|---------|----------|-------|
| **ChromaDB** | Local development | `VECTOR_BACKEND=chroma` |
| **Pinecone** | Production | `VECTOR_BACKEND=pinecone` + API key |

### AI Integration

- **OpenAI**: Enhanced answer synthesis (requires API key)
- **Fallback**: Best context selection (no API key needed)

## 📖 Usage Examples

### Basic Querying
```bash
# Simple question
curl "http://localhost:8000/query?q=what%20is%20machine%20learning"

# Get multiple contexts
curl "http://localhost:8000/query?q=explain%20AI&raw=true"

# Limit results
curl "http://localhost:8000/query?q=azure%20services&top_k=3"
```

### Document Upload
```bash
# Upload PDF via curl
curl -X POST "http://localhost:8000/ingest/pdf" \
  -F "file=@document.pdf" \
  -F "source=My Document"

# Ingest web content
curl -X POST "http://localhost:8000/ingest/url" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/article"}'
```

### Python Integration
```python
import requests

# Query the RAG system
response = requests.get(
    "http://localhost:8000/query",
    params={"q": "what is artificial intelligence", "top_k": 5}
)

answer = response.json()["answer"]
print(f"Answer: {answer}")
```

## 🔧 Development

### Environment Variables
```bash
# Vector Backend
VECTOR_BACKEND=pinecone          # or "chroma"

# Pinecone Configuration
PINECONE_API_KEY=your_key
PINECONE_INDEX_NAME=ragworks
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1

# OpenAI Configuration
OPENAI_API_KEY=your_key          # optional
LLM_MODEL=gpt-3.5-turbo

# Server Configuration
HOST=0.0.0.0
PORT=8000
```

### Testing
```bash
# Run tests
pytest

# Test specific functionality
python -c "import requests; print(requests.get('http://localhost:8000/health').json())"
```

## 🛠️ Production Deployment

### Docker Support (Coming Soon)
```dockerfile
# Dockerfile example
FROM python:3.11-slim
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "-m", "src.main"]
```

### Environment Setup
1. Set `VECTOR_BACKEND=pinecone` for production
2. Configure Pinecone API key
3. Set OpenAI API key for enhanced responses
4. Use environment-specific `.env` files

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📧 **Issues**: [GitHub Issues](https://github.com/your-username/Project2-RAG/issues)
- 📖 **Documentation**: Visit `/docs` endpoint when running
- 💬 **Discussions**: [GitHub Discussions](https://github.com/your-username/Project2-RAG/discussions)

## 🏆 Acknowledgments

- **FastAPI** for the excellent web framework
- **Pinecone** for vector database services
- **OpenAI** for language model integration
- **Sentence Transformers** for embedding models

---

**Built with ❤️ for the RAG community** 🚀