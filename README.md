# 🧠 Personal Knowledge Base

**RAG-Powered Personal Knowledge Management System**

An intelligent personal knowledge base built with Retrieval-Augmented Generation (RAG) technology, featuring semantic search, AI-powered insights, and contextual information retrieval.

## ✨ Features

### 🔍 Semantic Search
- **Vector Search** - Find information by meaning, not just keywords
- **Context-Aware** - Understands relationships between concepts
- **Intelligent Ranking** - Most relevant results first

### 🤖 AI-Powered Insights
- **Smart Summarization** - Automatically summarize your knowledge
- **Concept Linking** - Discover connections between notes
- **Question Answering** - Ask questions about your knowledge base

### 📚 Knowledge Organization
- **Flexible Tagging** - Organize with custom tags and categories
- **Hierarchical Structure** - Nested folders and collections
- **Quick Navigation** - Fast search and retrieval

### 🔄 RAG Integration
- **Document Embeddings** - Convert documents to vector embeddings
- **Retrieval System** - Efficient similarity search
- **Generation** - AI-powered content generation from your knowledge

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Vector database (Pinecone/Weaviate/Chroma)
- OpenAI API key or local LLM

### Installation

```bash
cd personal-knowledge-base
npm install
npm run dev
```

### Environment Variables

Create `.env.local`:
```env
VITE_OPENAI_API_KEY=your_openai_key
VITE_VECTOR_DB_URL=your_vector_db_url
VITE_VECTOR_DB_KEY=your_vector_db_key
```

## 🛠️ Tech Stack

### Frontend
- **React** - UI framework
- **TypeScript** - Type safety
- **TailwindCSS** - Styling
- **Vite** - Build tool

### Backend & AI
- **RAG Pipeline** - Retrieval-Augmented Generation
- **Vector Database** - Semantic search
- **LLM Integration** - OpenAI/Local models
- **Embeddings** - Document vectorization

### Database
- **Vector Store** - Semantic embeddings
- **Metadata Storage** - Document information
- **Full-text Search** - Keyword search backup

## 📁 Project Structure

```
Personal Knowledge Base/
├── personal-knowledge-base/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── lib/           # Utilities and helpers
│   │   ├── hooks/         # Custom React hooks
│   │   └── api/           # API integrations
│   ├── public/            # Static assets
│   └── package.json
└── NETLIFY_ENV_GUIDE.md  # Deployment guide
```

## 🎯 Key Features

### 1. Document Upload & Processing
- Upload PDF, TXT, MD, DOCX files
- Automatic text extraction
- Chunking for optimal retrieval
- Vector embedding generation

### 2. Semantic Search
```javascript
// Search your knowledge base
const results = await searchKnowledge({
  query: "machine learning algorithms",
  limit: 10,
  threshold: 0.7
});
```

### 3. AI-Powered Q&A
- Ask natural language questions
- Get contextual answers from your knowledge
- Source citations included

### 4. Knowledge Graphs
- Visualize connections between concepts
- Discover related information
- Explore knowledge clusters

## 🚀 Deployment

### Netlify (Recommended)
```bash
npm run build
netlify deploy --prod
```

See `NETLIFY_ENV_GUIDE.md` for detailed deployment instructions.

### Docker
```bash
docker build -t knowledge-base .
docker run -p 3000:3000 knowledge-base
```

## 📊 Architecture

```
User Input → Embedding → Vector Search → Relevant Docs → LLM → Response
                ↓
        Vector Database
                ↓
        Document Store
```

## 🔒 Privacy & Security

- **Local-first option** - Run entirely on your machine
- **Encrypted storage** - Protect sensitive information
- **Access control** - Manage who can view what
- **No tracking** - Your knowledge stays private

## 🤝 Contributing

Contributions welcome! Areas for improvement:
- Additional file format support
- Better UI/UX
- Advanced search filters
- Knowledge graph enhancements

## 📚 Use Cases

- **Research** - Organize research papers and findings
- **Learning** - Build a second brain for learning
- **Work** - Centralize work documentation
- **Creative Writing** - Store ideas and references
- **Code Snippets** - Personal code library

## 📧 Contact

**Ravi Bhatt**
- Email: ravihbhatt05@gmail.com
- GitHub: [@Ravi-H-Bhatt](https://github.com/Ravi-H-Bhatt)

## 📄 License

MIT License

---

<p align="center">
  <b>Your intelligent second brain 🧠</b>
</p>
