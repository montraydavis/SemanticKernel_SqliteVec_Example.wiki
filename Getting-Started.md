# Getting Started with SQLiteVec + Semantic Kernel

> **Build your first hybrid search system in under 10 minutes**

This guide walks you through setting up SQLiteVec with Microsoft Semantic Kernel and implementing your first hybrid search using Reciprocal Rank Fusion.

---

## 📋 Prerequisites

### **Required Software**
- **.NET 8.0 SDK** or later
- **Visual Studio 2022** or **Visual Studio Code** with C# extension
- **OpenAI API Key** (for embedding generation)

### **Verify Installation**
```bash
# Check .NET version
dotnet --version
# Should return 8.0.x or later
```

---

## 🔧 Environment Setup

### **1. Create New Project**
```bash
# Create solution and projects
dotnet new sln -n HybridSearch
dotnet new console -n HybridSearch.Demo
dotnet sln add HybridSearch.Demo
cd HybridSearch.Demo
```

### **2. Install Required Packages**
```bash
# Core Semantic Kernel packages
dotnet add package Microsoft.SemanticKernel --version 1.60.0
dotnet add package Microsoft.SemanticKernel.Connectors.SqliteVec --version 1.60.0-preview
dotnet add package Microsoft.SemanticKernel.Connectors.OpenAI --version 1.60.0

# Vector Data and Infrastructure
dotnet add package Microsoft.Extensions.VectorData.Abstractions --version 9.7.0
dotnet add package Microsoft.Data.Sqlite --version 9.0.7
dotnet add package Microsoft.Extensions.DependencyInjection --version 9.0.7
dotnet add package Microsoft.Extensions.Logging --version 9.0.7
```

### **3. Configure OpenAI API Key**
```bash
# Set environment variable (choose your platform)

# Windows
set OPENAI_API_KEY=your_openai_api_key_here

# macOS/Linux
export OPENAI_API_KEY=your_openai_api_key_here

# Or use .NET User Secrets (recommended for development)
dotnet user-secrets init
dotnet user-secrets set "OpenAI:ApiKey" "your_openai_api_key_here"
```

---

## 🏗️ First Hybrid Search Implementation

### **1. Define Your Data Model**

Create a model using VectorData attributes for SQLiteVec integration:

```csharp
using Microsoft.Extensions.VectorData;

public class Product
{
    [VectorStoreKey]
    public int ProductId { get; set; }
    
    [VectorStoreData]
    public string Name { get; set; } = string.Empty;
    
    [VectorStoreData]
    public string Description { get; set; } = string.Empty;
    
    [VectorStoreData]
    public string Category { get; set; } = string.Empty;
    
    [VectorStoreData]
    public double Price { get; set; }
    
    // Vector embedding for semantic search
    [VectorStoreVector(
        Dimensions: 1536, 
        DistanceFunction = DistanceFunction.CosineDistance)]
    public ReadOnlyMemory<float>? DescriptionEmbedding { get; set; }
}
```

### **2. Set Up SQLiteVec Collection**

Initialize your vector database:

```csharp
using Microsoft.SemanticKernel.Connectors.SqliteVec;

// Create SQLiteVec collection
var connectionString = "Data Source=products.db";
var collection = new SqliteCollection<int, Product>(connectionString, "products");

// Ensure collection exists
await collection.EnsureCollectionExistsAsync();
```

### **3. Configure Embedding Service**

Set up OpenAI embeddings with Semantic Kernel:

```csharp
using Microsoft.Extensions.AI;
using Microsoft.SemanticKernel.Connectors.OpenAI;

// Configure embedding generator
var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
var embeddingService = new OpenAIEmbeddingGenerator(
    "text-embedding-3-small", 
    apiKey);
```

### **4. Create Sample Data with Embeddings**

Add sample products to demonstrate hybrid search:

```csharp
var sampleProducts = new[]
{
    new Product 
    { 
        ProductId = 1, 
        Name = "Wireless Bluetooth Headphones", 
        Description = "Premium noise-canceling wireless headphones with 30-hour battery life",
        Category = "Electronics",
        Price = 199.99
    },
    new Product 
    { 
        ProductId = 2, 
        Name = "Organic Coffee Beans", 
        Description = "Single-origin Ethiopian coffee beans, medium roast, fair trade certified",
        Category = "Food & Beverage", 
        Price = 24.99
    },
    new Product 
    { 
        ProductId = 3, 
        Name = "Ergonomic Office Chair", 
        Description = "Adjustable lumbar support office chair with breathable mesh design",
        Category = "Furniture",
        Price = 349.99
    }
};

// Generate embeddings and store products
foreach (var product in sampleProducts)
{
    var embedding = await embeddingService.GenerateAsync(product.Description);
    product.DescriptionEmbedding = embedding.Vector;
    await collection.UpsertAsync(product);
}
```

### **5. Create FTS5 Table for Keyword Search**

Set up full-text search capability:

```csharp
using Microsoft.Data.Sqlite;

async Task CreateFtsTableAsync()
{
    const string createFtsSql = """
        CREATE VIRTUAL TABLE IF NOT EXISTS products_fts USING fts5(
            ProductId UNINDEXED,
            Name,
            Description,
            Category,
            Price UNINDEXED
        )
        """;

    using var connection = new SqliteConnection(connectionString);
    await connection.OpenAsync();
    
    using var command = connection.CreateCommand();
    command.CommandText = createFtsSql;
    await command.ExecuteNonQueryAsync();
    
    // Insert data into FTS table
    foreach (var product in sampleProducts)
    {
        const string insertSql = """
            INSERT OR REPLACE INTO products_fts 
            (ProductId, Name, Description, Category, Price)
            VALUES (@id, @name, @description, @category, @price)
            """;
            
        command.CommandText = insertSql;
        command.Parameters.Clear();
        command.Parameters.AddWithValue("@id", product.ProductId);
        command.Parameters.AddWithValue("@name", product.Name);
        command.Parameters.AddWithValue("@description", product.Description);
        command.Parameters.AddWithValue("@category", product.Category);
        command.Parameters.AddWithValue("@price", product.Price);
        
        await command.ExecuteNonQueryAsync();
    }
}

await CreateFtsTableAsync();
```

### **6. Implement Hybrid Search with RRF**

Create a search function that combines both approaches:

```csharp
public class HybridSearchResult
{
    public Product Product { get; set; }
    public double RRFScore { get; set; }
    public int? KeywordRank { get; set; }
    public int? VectorRank { get; set; }
    public string SearchType { get; set; } // "Hybrid", "Keyword", "Vector"
}

async Task<List<HybridSearchResult>> HybridSearchAsync(string query, int maxResults = 10)
{
    // RRF Configuration
    const double keywordWeight = 0.6;
    const double vectorWeight = 0.4;
    const int rrfConstant = 60;
    
    // 1. Parallel execution of both search methods
    var keywordTask = KeywordSearchAsync(query, maxResults * 2);
    var vectorTask = VectorSearchAsync(query, maxResults * 2);
    
    await Task.WhenAll(keywordTask, vectorTask);
    
    var keywordResults = await keywordTask;
    var vectorResults = await vectorTask;
    
    // 2. Apply Reciprocal Rank Fusion
    var rrfScores = new Dictionary<int, (Product Product, double Score, int? KwRank, int? VecRank)>();
    
    // Process keyword results
    for (int i = 0; i < keywordResults.Count; i++)
    {
        var product = keywordResults[i];
        var rank = i + 1;
        var score = keywordWeight / (rrfConstant + rank);
        
        rrfScores[product.ProductId] = (product, score, rank, null);
    }
    
    // Process vector results
    for (int i = 0; i < vectorResults.Count; i++)
    {
        var product = vectorResults[i];
        var rank = i + 1;
        var score = vectorWeight / (rrfConstant + rank);
        
        if (rrfScores.TryGetValue(product.ProductId, out var existing))
        {
            rrfScores[product.ProductId] = (
                existing.Product, 
                existing.Score + score, 
                existing.KwRank, 
                rank);
        }
        else
        {
            rrfScores[product.ProductId] = (product, score, null, rank);
        }
    }
    
    // 3. Return ranked results
    return rrfScores.Values
        .OrderByDescending(x => x.Score)
        .Take(maxResults)
        .Select(x => new HybridSearchResult
        {
            Product = x.Product,
            RRFScore = x.Score,
            KeywordRank = x.KwRank,
            VectorRank = x.VecRank,
            SearchType = (x.KwRank.HasValue && x.VecRank.HasValue) ? "Hybrid" :
                        x.KwRank.HasValue ? "Keyword" : "Vector"
        })
        .ToList();
}
```

### **7. Implement Helper Search Methods**

```csharp
// Keyword search using FTS5
async Task<List<Product>> KeywordSearchAsync(string query, int limit)
{
    const string sql = """
        SELECT ProductId, Name, Description, Category, Price
        FROM products_fts
        WHERE products_fts MATCH @query
        LIMIT @limit
        """;

    using var connection = new SqliteConnection(connectionString);
    await connection.OpenAsync();
    
    using var command = connection.CreateCommand();
    command.CommandText = sql;
    command.Parameters.AddWithValue("@query", query);
    command.Parameters.AddWithValue("@limit", limit);
    
    var results = new List<Product>();
    using var reader = await command.ExecuteReaderAsync();
    
    while (await reader.ReadAsync())
    {
        results.Add(new Product
        {
            ProductId = reader.GetInt32("ProductId"),
            Name = reader.GetString("Name"),
            Description = reader.GetString("Description"),
            Category = reader.GetString("Category"),
            Price = reader.GetDouble("Price")
        });
    }
    
    return results;
}

// Vector search using SQLiteVec
async Task<List<Product>> VectorSearchAsync(string query, int limit)
{
    var queryEmbedding = await embeddingService.GenerateAsync(query);
    
    var searchOptions = new VectorSearchOptions<Product>
    {
        VectorProperty = static p => p.DescriptionEmbedding
    };
    
    var results = new List<Product>();
    await foreach (var result in collection.SearchAsync(queryEmbedding, limit, searchOptions))
    {
        results.Add(result.Record);
    }
    
    return results;
}
```

---

## 🚀 Test Your Implementation

### **Run Sample Searches**

```csharp
// Test different query types
var queries = new[]
{
    "bluetooth headphones",           // Exact keyword match
    "comfortable seating furniture",  // Semantic similarity
    "premium audio equipment",        // Combination of both
    "Ethiopian coffee"               // Specific product feature
};

foreach (var query in queries)
{
    Console.WriteLine($"\n🔍 Searching for: '{query}'");
    Console.WriteLine(new string('=', 50));
    
    var results = await HybridSearchAsync(query, 5);
    
    foreach (var result in results)
    {
        Console.WriteLine($"  {result.Product.Name} - ${result.Product.Price}");
        Console.WriteLine($"    Category: {result.Product.Category}");
        Console.WriteLine($"    Type: {result.SearchType} (RRF: {result.RRFScore:F4})");
        Console.WriteLine($"    Ranks: Keyword={result.KeywordRank?.ToString() ?? "N/A"}, Vector={result.VectorRank?.ToString() ?? "N/A"}");
        Console.WriteLine();
    }
}
```

---

## 📊 Understanding the Results

### **RRF Score Interpretation**
- **Higher scores** = more relevant results
- **Hybrid results** = found by both keyword and vector search
- **Single-method results** = found by only one search type

### **Search Type Classification**
- **"Hybrid"**: Result appears in both keyword and vector search
- **"Keyword"**: Only found through FTS5 exact matching
- **"Vector"**: Only found through semantic similarity

### **Performance Expectations**
- **Setup time**: ~1-2 seconds for embedding generation
- **Search time**: ~50-200ms for hybrid search
- **Memory usage**: Minimal overhead with SQLite efficiency

---

## 🎯 Next Steps

### **Explore Advanced Features**
- **[[RRF Algorithm](https://claude.ai/chat/RRF-Algorithm)](RRF-Algorithm)** - Understand the mathematical foundation
- **[[SQLiteVec Configuration](https://claude.ai/chat/SQLiteVec-Configuration)](SQLiteVec-Configuration)** - Optimize performance settings
- **[[Query Optimization](https://claude.ai/chat/Query-Optimization)](Query-Optimization)** - Improve search speed and relevance

### **Scale Your Implementation**
- **[[Performance Optimization](https://claude.ai/chat/Performance-Optimization)](Performance-Optimization)** - Handle larger datasets
- **[[Monitoring and Metrics](https://claude.ai/chat/Monitoring-and-Metrics)](Monitoring-and-Metrics)** - Track search quality and performance
- **[[Embedding Integration](https://claude.ai/chat/Embedding-Integration)](Embedding-Integration)** - Explore alternative embedding providers

### **Production Considerations**
- Connection pooling and resource management
- Error handling and resilience patterns
- Caching strategies for embeddings
- Index maintenance and updates

---

## 🤝 Common Patterns

### **Configuration Management**
```csharp
public record SearchConfiguration
{
    public double KeywordWeight { get; init; } = 0.6;
    public double VectorWeight { get; init; } = 0.4;
    public int RrfConstant { get; init; } = 60;
    public int SearchMultiplier { get; init; } = 2;
}
```

### **Dependency Injection Setup**
```csharp
services.AddSingleton<SqliteCollection<int, Product>>(provider =>
    new SqliteCollection<int, Product>(connectionString, "products"));

services.AddOpenAIEmbeddingGenerator("text-embedding-3-small", apiKey);
```

### **Error Handling**
```csharp
try
{
    var results = await HybridSearchAsync(query);
    return results;
}
catch (SqliteException ex)
{
    // Handle database errors
    logger.LogError(ex, "Database error during search");
    throw;
}
catch (HttpRequestException ex)
{
    // Handle embedding API errors
    logger.LogError(ex, "Embedding generation failed");
    throw;
}
```

---

**✅ Congratulations!** You've successfully implemented hybrid search with SQLiteVec, Semantic Kernel, and RRF. Your system now combines the precision of keyword search with the intelligence of semantic understanding.

**👉 Ready to dive deeper?** Explore the [[Technology Deep Dives](https://claude.ai/chat/Home#technology-deep-dives)](Home#technology-deep-dives) to master advanced features and optimization techniques.