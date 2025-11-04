---
layout: default
title: Examples
nav_order: 5
---

# MCP Examples

Practical examples demonstrating common MCP usage patterns.

## Table of Contents

- [Basic Connection](#basic-connection)
- [Context Management](#context-management)
- [Query Patterns](#query-patterns)
- [Error Handling](#error-handling)
- [Advanced Usage](#advanced-usage)

## Basic Connection

### Simple Client Setup

```javascript
const { MCPClient } = require('@modelcontextprotocol/sdk');

// Initialize the client
const client = new MCPClient({
  apiKey: process.env.MCP_API_KEY,
  endpoint: 'https://api.example.com/mcp',
  timeout: 30000
});

// Connect and verify
async function initialize() {
  try {
    await client.connect();
    console.log('Connected to MCP');

    const status = await client.getStatus();
    console.log('Connection status:', status);
  } catch (error) {
    console.error('Failed to connect:', error);
  }
}

initialize();
```

### Using Configuration Files

```javascript
// config/mcp.config.js
module.exports = {
  development: {
    apiKey: process.env.MCP_DEV_KEY,
    endpoint: 'https://dev-api.example.com/mcp'
  },
  production: {
    apiKey: process.env.MCP_PROD_KEY,
    endpoint: 'https://api.example.com/mcp'
  }
};

// app.js
const config = require('./config/mcp.config.js');
const env = process.env.NODE_ENV || 'development';

const client = new MCPClient(config[env]);
```

## Context Management

### Setting Workspace Context

```javascript
// Set context for a specific project
async function setProjectContext(projectPath) {
  const context = {
    workspace: projectPath,
    files: [
      'src/index.js',
      'src/utils.js',
      'package.json'
    ],
    metadata: {
      language: 'javascript',
      framework: 'express'
    }
  };

  const result = await client.setContext(context);
  return result.context_id;
}

// Usage
const contextId = await setProjectContext('/path/to/project');
console.log('Context created:', contextId);
```

### Dynamic Context Building

```javascript
const fs = require('fs').promises;
const path = require('path');

async function buildContextFromDirectory(dirPath, extensions = ['.js', '.ts']) {
  const files = [];

  async function scan(dir) {
    const entries = await fs.readdir(dir, { withFileTypes: true });

    for (const entry of entries) {
      const fullPath = path.join(dir, entry.name);

      if (entry.isDirectory() && !entry.name.startsWith('.')) {
        await scan(fullPath);
      } else if (entry.isFile()) {
        const ext = path.extname(entry.name);
        if (extensions.includes(ext)) {
          files.push(fullPath);
        }
      }
    }
  }

  await scan(dirPath);

  return {
    workspace: dirPath,
    files: files,
    metadata: {
      totalFiles: files.length,
      extensions: extensions
    }
  };
}

// Usage
const context = await buildContextFromDirectory('./src', ['.js', '.jsx']);
const contextId = await client.setContext(context);
```

## Query Patterns

### Basic Query

```javascript
async function simpleQuery(question, contextId) {
  const response = await client.query({
    session_id: client.sessionId,
    context_id: contextId,
    query: question,
    options: {
      temperature: 0.7,
      max_tokens: 500
    }
  });

  return response.response;
}

// Usage
const answer = await simpleQuery(
  'Explain the purpose of index.js',
  contextId
);
console.log(answer);
```

### Batch Queries

```javascript
async function batchQueries(questions, contextId) {
  const promises = questions.map(q =>
    client.query({
      session_id: client.sessionId,
      context_id: contextId,
      query: q,
      options: { max_tokens: 300 }
    })
  );

  const results = await Promise.all(promises);
  return results.map(r => r.response);
}

// Usage
const questions = [
  'What are the main dependencies?',
  'What is the project structure?',
  'Are there any security concerns?'
];

const answers = await batchQueries(questions, contextId);
answers.forEach((answer, i) => {
  console.log(`Q: ${questions[i]}`);
  console.log(`A: ${answer}\n`);
});
```

### Streaming Responses

```javascript
async function streamingQuery(question, contextId) {
  const stream = await client.queryStream({
    session_id: client.sessionId,
    context_id: contextId,
    query: question
  });

  let fullResponse = '';

  for await (const chunk of stream) {
    process.stdout.write(chunk);
    fullResponse += chunk;
  }

  return fullResponse;
}

// Usage
console.log('Response:');
const response = await streamingQuery(
  'Provide a detailed code review',
  contextId
);
```

## Error Handling

### Robust Error Handling

```javascript
class MCPError extends Error {
  constructor(message, code, details) {
    super(message);
    this.name = 'MCPError';
    this.code = code;
    this.details = details;
  }
}

async function safeQuery(query, contextId, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await client.query({
        session_id: client.sessionId,
        context_id: contextId,
        query: query
      });

      return response;

    } catch (error) {
      console.error(`Attempt ${attempt} failed:`, error.message);

      if (error.code === 'RATE_LIMIT') {
        const delay = error.retryAfter || 1000 * attempt;
        console.log(`Rate limited. Waiting ${delay}ms...`);
        await new Promise(resolve => setTimeout(resolve, delay));
        continue;
      }

      if (error.code === 'AUTH_FAILED') {
        console.log('Re-authenticating...');
        await client.connect();
        continue;
      }

      if (attempt === maxRetries) {
        throw new MCPError(
          'Max retries reached',
          'MAX_RETRIES',
          { originalError: error }
        );
      }

      // Exponential backoff for other errors
      const delay = Math.min(1000 * Math.pow(2, attempt - 1), 10000);
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
}

// Usage
try {
  const response = await safeQuery('Your question here', contextId);
  console.log(response);
} catch (error) {
  if (error instanceof MCPError) {
    console.error('MCP Error:', error.code, error.message);
  } else {
    console.error('Unexpected error:', error);
  }
}
```

### Circuit Breaker Pattern

```javascript
class CircuitBreaker {
  constructor(threshold = 5, timeout = 60000) {
    this.failureCount = 0;
    this.threshold = threshold;
    this.timeout = timeout;
    this.state = 'CLOSED'; // CLOSED, OPEN, HALF_OPEN
    this.nextAttempt = Date.now();
  }

  async execute(operation) {
    if (this.state === 'OPEN') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is OPEN');
      }
      this.state = 'HALF_OPEN';
    }

    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }

  onSuccess() {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }

  onFailure() {
    this.failureCount++;
    if (this.failureCount >= this.threshold) {
      this.state = 'OPEN';
      this.nextAttempt = Date.now() + this.timeout;
    }
  }
}

// Usage
const breaker = new CircuitBreaker();

async function protectedQuery(query, contextId) {
  return breaker.execute(async () => {
    return await client.query({
      session_id: client.sessionId,
      context_id: contextId,
      query: query
    });
  });
}
```

## Advanced Usage

### Custom Query Wrapper

```javascript
class MCPQueryBuilder {
  constructor(client) {
    this.client = client;
    this.query = '';
    this.context = null;
    this.options = {};
  }

  withQuery(query) {
    this.query = query;
    return this;
  }

  withContext(contextId) {
    this.context = contextId;
    return this;
  }

  withTemperature(temp) {
    this.options.temperature = temp;
    return this;
  }

  withMaxTokens(tokens) {
    this.options.max_tokens = tokens;
    return this;
  }

  async execute() {
    return await this.client.query({
      session_id: this.client.sessionId,
      context_id: this.context,
      query: this.query,
      options: this.options
    });
  }
}

// Usage
const response = await new MCPQueryBuilder(client)
  .withQuery('Analyze this code for bugs')
  .withContext(contextId)
  .withTemperature(0.3)
  .withMaxTokens(1000)
  .execute();
```

### Caching Layer

```javascript
class MCPCache {
  constructor(client, ttl = 300000) { // 5 minute TTL
    this.client = client;
    this.cache = new Map();
    this.ttl = ttl;
  }

  generateKey(query, contextId) {
    return `${contextId}:${query}`;
  }

  async query(query, contextId) {
    const key = this.generateKey(query, contextId);
    const cached = this.cache.get(key);

    if (cached && Date.now() - cached.timestamp < this.ttl) {
      console.log('Cache hit');
      return cached.response;
    }

    console.log('Cache miss');
    const response = await this.client.query({
      session_id: this.client.sessionId,
      context_id: contextId,
      query: query
    });

    this.cache.set(key, {
      response: response,
      timestamp: Date.now()
    });

    return response;
  }

  clear() {
    this.cache.clear();
  }

  clearExpired() {
    const now = Date.now();
    for (const [key, value] of this.cache.entries()) {
      if (now - value.timestamp >= this.ttl) {
        this.cache.delete(key);
      }
    }
  }
}

// Usage
const cachedClient = new MCPCache(client);
const response1 = await cachedClient.query('question', contextId); // API call
const response2 = await cachedClient.query('question', contextId); // Cached
```

### Integration with Express.js

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Middleware to ensure MCP client is connected
app.use(async (req, res, next) => {
  if (!client.isConnected()) {
    await client.connect();
  }
  next();
});

// Endpoint for queries
app.post('/api/query', async (req, res) => {
  try {
    const { query, contextId } = req.body;

    if (!query) {
      return res.status(400).json({ error: 'Query is required' });
    }

    const response = await client.query({
      session_id: client.sessionId,
      context_id: contextId,
      query: query
    });

    res.json({
      success: true,
      data: response
    });

  } catch (error) {
    console.error('Query error:', error);
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});

// Endpoint to create context
app.post('/api/context', async (req, res) => {
  try {
    const { workspace, files } = req.body;

    const context = await client.setContext({
      workspace,
      files
    });

    res.json({
      success: true,
      contextId: context.context_id
    });

  } catch (error) {
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

## More Examples

For more examples and complete projects, visit:
- [GitHub Examples Repository](#)
- [Community Contributions](#)
- [Video Tutorials](#)

---

*Want to contribute your own examples? Submit a pull request!*
