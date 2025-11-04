---
layout: default
title: API Reference
nav_order: 3
---

# API Reference

Complete API reference for the Model Context Protocol.

## Core Concepts

### Protocol Overview

The Model Context Protocol (MCP) defines a set of endpoints and data structures for AI model integration with development environments.

### Authentication

All API requests require authentication using an API key:

```http
Authorization: Bearer YOUR_API_KEY
```

## Endpoints

### Connection Management

#### `POST /connect`

Establish a connection to the MCP service.

**Request:**
```json
{
  "client_id": "string",
  "version": "1.0"
}
```

**Response:**
```json
{
  "session_id": "string",
  "status": "connected",
  "capabilities": ["query", "context", "completion"]
}
```

#### `POST /disconnect`

Terminate an active MCP session.

**Request:**
```json
{
  "session_id": "string"
}
```

**Response:**
```json
{
  "status": "disconnected"
}
```

### Context Operations

#### `POST /context/set`

Set the context for model operations.

**Request:**
```json
{
  "session_id": "string",
  "context": {
    "workspace": "string",
    "files": ["array", "of", "paths"],
    "metadata": {}
  }
}
```

**Response:**
```json
{
  "context_id": "string",
  "status": "success"
}
```

#### `GET /context/{context_id}`

Retrieve context information.

**Response:**
```json
{
  "context_id": "string",
  "workspace": "string",
  "files": [],
  "created_at": "timestamp"
}
```

### Query Operations

#### `POST /query`

Submit a query to the model with context.

**Request:**
```json
{
  "session_id": "string",
  "context_id": "string",
  "query": "string",
  "options": {
    "temperature": 0.7,
    "max_tokens": 1000
  }
}
```

**Response:**
```json
{
  "query_id": "string",
  "response": "string",
  "metadata": {
    "tokens_used": 150,
    "processing_time_ms": 1200
  }
}
```

## Data Types

### Context Object

```typescript
interface Context {
  workspace: string;
  files: string[];
  metadata?: Record<string, any>;
  filters?: string[];
}
```

### Query Options

```typescript
interface QueryOptions {
  temperature?: number;  // 0.0 to 1.0
  max_tokens?: number;   // Maximum response length
  top_p?: number;        // Nucleus sampling parameter
  model?: string;        // Model identifier
}
```

### Response Object

```typescript
interface Response {
  query_id: string;
  response: string;
  metadata: {
    tokens_used: number;
    processing_time_ms: number;
    model: string;
  };
  error?: string;
}
```

## Error Codes

| Code | Description | Action |
|------|-------------|--------|
| 400 | Bad Request | Check request format |
| 401 | Unauthorized | Verify API key |
| 403 | Forbidden | Check permissions |
| 404 | Not Found | Verify resource ID |
| 429 | Rate Limited | Reduce request rate |
| 500 | Server Error | Retry or contact support |

## Rate Limits

- **Free tier**: 100 requests per hour
- **Pro tier**: 1,000 requests per hour
- **Enterprise**: Custom limits

Rate limit headers:
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1609459200
```

## Best Practices

1. **Reuse Sessions**: Maintain session connections instead of creating new ones for each request
2. **Batch Requests**: Group related queries when possible
3. **Cache Contexts**: Store frequently-used context IDs
4. **Handle Errors**: Implement proper error handling and retries
5. **Monitor Rate Limits**: Track your usage to avoid hitting limits

## SDK Support

Official SDKs are available for:
- JavaScript/TypeScript
- Python
- Go
- Java
- Ruby

See the [Getting Started Guide](./getting-started.md) for installation instructions.

## Versioning

The API uses semantic versioning. Current version: **1.0.0**

Breaking changes will be announced with:
- 90-day deprecation notice
- Migration guides
- Version compatibility matrix

## Support

For API questions or issues:
- [GitHub Issues](https://github.com/jmanhype/mcp-documentation/issues)
- [API Status Page](#)
- [Community Forum](#)

---

*API subject to change. Check the changelog for updates.*
