# Welcome to the SQLiteVec + Semantic Kernel Wiki

> **Master hybrid search with SQLiteVec, Microsoft Semantic Kernel, and Reciprocal Rank Fusion**

This wiki provides comprehensive technical documentation for implementing production-ready hybrid search systems using SQLiteVec as your vector database, Microsoft Semantic Kernel for AI orchestration, and RRF for intelligent result fusion.

---

## 🎯 What You'll Learn

### **Core Technologies**
- **SQLiteVec**: Lightweight vector database extension for SQLite
- **Microsoft Semantic Kernel**: AI orchestration framework with VectorData abstractions
- **Reciprocal Rank Fusion (RRF)**: Scientific algorithm for merging search results

### **Key Capabilities**
- Combine keyword precision with semantic understanding
- Store and retrieve high-dimensional embeddings efficiently
- Implement scientifically-proven result fusion algorithms
- Scale from prototype to production workloads

---

## 🚀 Quick Navigation

### **Start Here**
- **[[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)** - Prerequisites, setup, and first example
- **[[Hybrid Search Implementation](https://claude.ai/chat/Hybrid-Search-Implementation)](Hybrid-Search-Implementation)** - Core implementation patterns

### **Technology Deep Dives**
- **[[SQLiteVec Fundamentals](https://claude.ai/chat/SQLiteVec-Fundamentals)](SQLiteVec-Fundamentals)** - Vector storage and distance functions
- **[[SQLiteVec Configuration](https://claude.ai/chat/SQLiteVec-Configuration)](SQLiteVec-Configuration)** - Performance and setup options
- **[[SQLiteVec VectorData Attributes](https://claude.ai/chat/SQLiteVec-VectorData-Attributes)](SQLiteVec-VectorData-Attributes)** - Schema design with attributes
- **[[Semantic Kernel Integration](https://claude.ai/chat/Semantic-Kernel-Integration)](Semantic-Kernel-Integration)** - VectorData abstractions and memory stores
- **[[RRF Algorithm](https://claude.ai/chat/RRF-Algorithm)](RRF-Algorithm)** - Mathematical foundation and implementation
- **[[RRF Advanced Techniques](https://claude.ai/chat/RRF-Advanced-Techniques)](RRF-Advanced-Techniques)** - Dynamic weighting and optimization

### **Implementation Guides**
- **[[Embedding Integration](https://claude.ai/chat/Embedding-Integration)](Embedding-Integration)** - OpenAI and alternative providers
- **[[Query Optimization](https://claude.ai/chat/Query-Optimization)](Query-Optimization)** - FTS5 and vector search tuning

### **Performance & Monitoring**
- **[[Performance Optimization](https://claude.ai/chat/Performance-Optimization)](Performance-Optimization)** - Speed and memory optimization
- **[[Monitoring and Metrics](https://claude.ai/chat/Monitoring-and-Metrics)](Monitoring-and-Metrics)** - KPIs and health monitoring

### **Reference**
- **[[Configuration Reference](https://claude.ai/chat/Configuration-Reference)](Configuration-Reference)** - Complete settings guide
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - Key interfaces and methods
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Frequently asked questions

---

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   User Query    │───▶│  Hybrid Search   │───▶│  Ranked Results │
│  "luxury spa"   │    │     Engine       │    │   (RRF Fused)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
        ┌───────────────┐ ┌──────────────┐ ┌─────────────┐
        │ FTS5 Keyword  │ │ SQLiteVec    │ │ Reciprocal  │
        │    Search     │ │ Vector Search│ │ Rank Fusion │
        │               │ │              │ │    (RRF)    │
        └───────────────┘ └──────────────┘ └─────────────┘
                │               │               │
                ▼               ▼               ▼
        ┌───────────────┐ ┌──────────────┐ ┌─────────────┐
        │ "luxury" exact│ │ Semantic     │ │ Weight:     │
        │ matches       │ │ similarity   │ │ 60% + 40%   │
        └───────────────┘ └──────────────┘ └─────────────┘
```

### **Search Flow**
1. **Query Processing**: Parse user input and generate embeddings
2. **Parallel Execution**: Run FTS5 keyword search and SQLiteVec vector search simultaneously
3. **Result Fusion**: Apply RRF algorithm to merge and rank results intelligently
4. **Final Results**: Return optimally ranked results combining both search methods

---

## 🎯 Use Cases

### **Ideal Applications**
- **E-commerce**: Product search with both exact matches and semantic discovery
- **Knowledge Bases**: Technical documentation with keyword precision + concept understanding
- **Content Discovery**: Media platforms finding similar content across multiple dimensions
- **Customer Support**: Match user queries to knowledge base articles effectively

### **When This Architecture Excels**
- Mixed query types (keywords + natural language)
- Domain-specific terminology requirements
- Need for both precision and recall
- Performance-critical applications requiring SQLite's reliability

---

## 📊 Performance Characteristics

### **Typical Metrics** (from tutorial examples)
- **Search Latency**: 50-300ms for hybrid search
- **Memory Usage**: ~171KB per search operation
- **Embedding Dimensions**: 1536 (OpenAI text-embedding-3-small)
- **Database Size**: Efficient storage with SQLite's proven architecture

### **Scalability**
- **Development**: Single file deployment with SQLite
- **Production**: Scales to millions of vectors with proper indexing
- **Flexibility**: Easy to prototype, robust enough for production

---

## 💡 Getting Started

Ready to build your first hybrid search system?

**👉 [[Start with Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started)** - Set up your environment and run your first hybrid search in under 10 minutes.

**👉 [[View Live Examples](https://github.com/your-org/semantic-kernel-sqlitevec-tutorial)](https://github.com/your-org/semantic-kernel-sqlitevec-tutorial)** - Complete working implementation with Jupyter notebook.

**👉 [[Listen to Audio Guide](https://github.com/your-org/semantic-kernel-sqlitevec-tutorial/blob/main/Assets/)](https://github.com/your-org/semantic-kernel-sqlitevec-tutorial/blob/main/Assets/)** - Comprehensive audio walkthrough of the entire implementation.

---

## 🤝 Contributing

This wiki is a living document. If you find gaps, errors, or have improvements:

1. **Issues**: Report problems or suggest enhancements
2. **Discussions**: Share your implementation experiences
3. **Examples**: Contribute real-world use cases and optimizations

---

*Master the art of hybrid search with the most comprehensive SQLiteVec + Semantic Kernel documentation available.*