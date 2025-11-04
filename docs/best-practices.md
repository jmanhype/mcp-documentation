---
layout: default
title: Best Practices
nav_order: 4
---

# Best Practices

Guidelines for effectively using the Model Context Protocol in your projects.

## Architecture & Design

### Context Management

**DO:**
- Keep context focused and relevant
- Update context when workspace changes
- Clean up unused contexts
- Use appropriate granularity for file selection

**DON'T:**
- Include entire large codebases without filtering
- Leave stale contexts active
- Mix unrelated contexts
- Ignore context size limits

### Connection Handling

```javascript
// Good: Reuse connections
const client = new MCPClient(config);
await client.connect();

try {
  await client.query(query1);
  await client.query(query2);
} finally {
  await client.disconnect();
}

// Bad: Creating new connections repeatedly
for (const query of queries) {
  const client = new MCPClient(config);
  await client.connect();
  await client.query(query);
  await client.disconnect(); // Wasteful
}
```

## Performance Optimization

### Caching Strategies

1. **Context Caching**: Store frequently-used contexts
2. **Response Caching**: Cache common queries
3. **Session Pooling**: Reuse authenticated sessions

### Request Optimization

```javascript
// Good: Batch related operations
const results = await client.batchQuery([
  { query: query1, context: ctx1 },
  { query: query2, context: ctx1 },
  { query: query3, context: ctx1 }
]);

// Bad: Sequential individual requests
const result1 = await client.query(query1, ctx1);
const result2 = await client.query(query2, ctx1);
const result3 = await client.query(query3, ctx1);
```

## Security

### API Key Management

**CRITICAL:**
- Never commit API keys to version control
- Use environment variables or secure vaults
- Rotate keys regularly
- Use separate keys for dev/staging/prod

```javascript
// Good: Environment variables
const client = new MCPClient({
  apiKey: process.env.MCP_API_KEY
});

// Bad: Hardcoded keys
const client = new MCPClient({
  apiKey: 'sk-1234567890abcdef' // NEVER DO THIS
});
```

### Data Privacy

- Avoid sending sensitive data in context
- Implement data filtering before MCP queries
- Use private endpoints for sensitive operations
- Audit and log all API interactions

## Error Handling

### Robust Error Management

```javascript
// Good: Comprehensive error handling
try {
  const response = await client.query(query);
  return response;
} catch (error) {
  if (error.code === 'RATE_LIMIT') {
    // Implement backoff strategy
    await sleep(error.retryAfter);
    return retry(query);
  } else if (error.code === 'AUTH_FAILED') {
    // Refresh authentication
    await client.reauthenticate();
    return retry(query);
  } else {
    // Log and handle unexpected errors
    logger.error('MCP query failed', error);
    throw new MCPError('Query failed', error);
  }
}

// Bad: Generic error handling
try {
  return await client.query(query);
} catch (error) {
  console.log('Error:', error); // Too generic
  return null;
}
```

### Retry Logic

Implement exponential backoff for retries:

```javascript
async function retryWithBackoff(operation, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await operation();
    } catch (error) {
      if (i === maxRetries - 1) throw error;

      const delay = Math.min(1000 * Math.pow(2, i), 10000);
      await sleep(delay);
    }
  }
}
```

## Monitoring & Observability

### Logging

```javascript
// Comprehensive logging
logger.info('MCP query started', {
  query_id: response.query_id,
  context_size: context.files.length,
  timestamp: Date.now()
});

logger.info('MCP query completed', {
  query_id: response.query_id,
  tokens_used: response.metadata.tokens_used,
  duration_ms: response.metadata.processing_time_ms
});
```

### Metrics to Track

- Request latency (p50, p95, p99)
- Error rates by error type
- Token usage per request
- Context size distribution
- Session duration
- Rate limit proximity

## Testing

### Unit Testing

```javascript
describe('MCP Integration', () => {
  let client;

  beforeEach(() => {
    client = new MCPClient(testConfig);
  });

  afterEach(async () => {
    await client.disconnect();
  });

  it('should handle valid queries', async () => {
    const response = await client.query({
      query: 'test query',
      context: testContext
    });

    expect(response).toBeDefined();
    expect(response.query_id).toBeTruthy();
  });

  it('should handle errors gracefully', async () => {
    await expect(
      client.query({ query: null })
    ).rejects.toThrow();
  });
});
```

### Integration Testing

- Test with realistic context sizes
- Validate error handling paths
- Test rate limiting behavior
- Verify authentication flows

## Cost Optimization

### Token Management

- Use appropriate `max_tokens` limits
- Implement response streaming for large outputs
- Cache common responses
- Monitor token usage per feature

### Context Optimization

```javascript
// Good: Selective file inclusion
const context = {
  files: relevantFiles.filter(f =>
    f.endsWith('.js') && !f.includes('test')
  ).slice(0, 50)
};

// Bad: Including everything
const context = {
  files: allProjectFiles // Could be thousands of files
};
```

## Development Workflow

### Version Control

- Use feature branches for MCP integrations
- Test thoroughly before merging
- Document breaking changes
- Maintain backwards compatibility

### Code Organization

```
project/
├── mcp/
│   ├── client.js       # MCP client wrapper
│   ├── contexts.js     # Context management
│   ├── queries.js      # Query builders
│   └── utils.js        # Helper functions
├── config/
│   └── mcp.config.js   # MCP configuration
└── tests/
    └── mcp.test.js     # MCP tests
```

## Common Pitfalls

### ❌ Anti-Patterns to Avoid

1. **Polling for results**: Use callbacks/webhooks instead
2. **Ignoring rate limits**: Implement proper throttling
3. **Storing tokens in code**: Use secure configuration
4. **No error handling**: Always handle errors gracefully
5. **Oversized contexts**: Filter and limit context data
6. **Not cleaning up**: Disconnect and release resources

## Checklist for Production

- [ ] API keys stored securely
- [ ] Error handling implemented
- [ ] Rate limiting handled
- [ ] Monitoring and logging in place
- [ ] Tests cover critical paths
- [ ] Documentation updated
- [ ] Performance benchmarks met
- [ ] Security review completed

## Resources

- [API Reference](./api-reference.md)
- [Getting Started Guide](./getting-started.md)
- [Example Projects](./examples.md)
- [Troubleshooting Guide](#)

---

*Have suggestions for additional best practices? Contribute to this documentation!*
