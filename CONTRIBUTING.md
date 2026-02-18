# Contributing to RAGWorks

Thank you for your interest in contributing to RAGWorks! 🎉

## 🚀 Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Project2-RAG.git
   cd Project2-RAG
   ```
3. **Set up development environment**:
   ```bash
   chmod +x scripts/setup.sh
   ./scripts/setup.sh
   ```

## 🔧 Development Setup

### Prerequisites
- Python 3.9 or higher
- Git
- Virtual environment support

### Local Development
```bash
# Activate virtual environment
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in development mode
pip install -e .

# Run the server
python -m src.main
```

## 🧪 Testing

Run tests before submitting any changes:

```bash
# Run all tests
chmod +x scripts/run_tests.sh
./scripts/run_tests.sh

# Or run manually
python -m pytest tests/ -v
flake8 src/ --max-line-length=127
```

## 📝 Code Style

- Follow **PEP 8** Python style guidelines
- Use **type hints** where possible
- Write **docstrings** for functions and classes
- Keep line length under **127 characters**
- Use **meaningful variable names**

## 🔍 Pull Request Process

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/amazing-feature
   ```

2. **Make your changes** and commit:
   ```bash
   git add .
   git commit -m "Add amazing feature"
   ```

3. **Push to your fork**:
   ```bash
   git push origin feature/amazing-feature
   ```

4. **Create a Pull Request** on GitHub

### PR Requirements
- ✅ All tests pass
- ✅ Code follows style guidelines
- ✅ Documentation is updated
- ✅ Commit messages are clear
- ✅ No merge conflicts

## 📋 Issue Reporting

When reporting bugs or requesting features:

1. **Check existing issues** first
2. **Use issue templates** when available
3. **Provide clear reproduction steps**
4. **Include environment details**:
   - Python version
   - Operating system
   - RAGWorks version

## 🏗️ Architecture

```
src/
├── api.py              # FastAPI application
├── main.py             # Application entry point
├── core/               # Core functionality
│   ├── settings.py     # Configuration
│   └── generation.py   # Answer generation
├── vector/             # Vector store implementations
│   ├── base.py         # Base interface
│   ├── chroma_store.py # ChromaDB implementation
│   └── pinecone_store.py # Pinecone implementation
└── ingest/             # Data ingestion
    └── ingest.py       # PDF/URL processing
```

## 🎯 Feature Ideas

Some areas where contributions are welcome:

- 🤖 **Enhanced LLM integration** (more providers)
- 🔍 **Advanced search features** (hybrid search, reranking)
- 📊 **Monitoring and analytics**
- 🛡️ **Security improvements** (rate limiting, input validation)
- 📱 **Frontend interface** (Streamlit, React)
- 🐳 **Deployment tools** (Kubernetes, Terraform)

## 📞 Getting Help

- 💬 **GitHub Discussions** for questions
- 🐛 **GitHub Issues** for bugs
- 📧 **Email** for security issues

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for helping make RAGWorks better! 🚀
