---
layout: default
title: Troubleshooting
nav_order: 6
---

# Troubleshooting

Common issues and their solutions when working with the Model Context Protocol.

## Connection Issues

### Cannot Connect to MCP Service

**Symptoms:**
- Connection timeout errors
- "Failed to establish connection" messages
- Network-related errors

**Solutions:**

1. **Verify endpoint URL**:
   ```javascript
   // Check your configuration
   console.log(client.config.endpoint);
   ```

2. **Check network connectivity**:
   ```bash
   curl -I https://api.example.com/mcp
   ```

3. **Verify firewall settings**: Ensure ports are not blocked

4. **Check API status**: Visit the status page for service health

### Authentication Failures

**Symptoms:**
- 401 Unauthorized errors
- "Invalid API key" messages
- Token expiration errors

**Solutions:**

1. **Verify API key is set**:
   ```bash
   echo $MCP_API_KEY
   ```

2. **Check key format**: Ensure no extra spaces or quotes

3. **Regenerate key**: If necessary, create a new API key

4. **Verify permissions**: Ensure your key has required scopes

## Context Problems

### Context Too Large

**Error**: `Context size exceeds maximum allowed`

**Solutions:**

1. **Filter files more aggressively**:
   ```javascript
   const files = allFiles
     .filter(f => f.endsWith('.js'))
     .slice(0, 50); // Limit to 50 files
   ```

2. **Use include/exclude patterns**:
   ```javascript
   const context = {
     workspace: projectPath,
     files: files,
     filters: {
       exclude: ['node_modules/**', 'dist/**', '*.test.js']
     }
   };
   ```

3. **Split into multiple contexts**: Create separate contexts for different parts

### Context Not Found

**Error**: `Context ID xyz not found`

**Solutions:**

1. **Verify context ID**: Check that the ID is correct

2. **Check context expiration**: Contexts may expire after inactivity

3. **Recreate context**:
   ```javascript
   const newContextId = await client.setContext(contextData);
   ```

## Query Issues

### Rate Limit Exceeded

**Error**: `429 Too Many Requests`

**Solutions:**

1. **Implement rate limiting**:
   ```javascript
   const rateLimit = require('express-rate-limit');

   const limiter = rateLimit({
     windowMs: 60 * 1000, // 1 minute
     max: 10 // 10 requests per minute
   });
   ```

2. **Add delays between requests**:
   ```javascript
   await new Promise(resolve => setTimeout(resolve, 1000));
   ```

3. **Use batch operations**: Combine multiple queries

4. **Upgrade plan**: Consider a higher tier if needed

### Timeout Errors

**Error**: `Request timeout after 30000ms`

**Solutions:**

1. **Increase timeout**:
   ```javascript
   const client = new MCPClient({
     timeout: 60000 // 60 seconds
   });
   ```

2. **Reduce context size**: Smaller contexts process faster

3. **Optimize queries**: Be more specific in your questions

4. **Use streaming**: For long-running operations

### Unexpected Responses

**Issue**: Responses don't match expectations

**Solutions:**

1. **Check temperature setting**: Lower for more deterministic results
   ```javascript
   options: { temperature: 0.1 }
   ```

2. **Refine your query**: Be more specific

3. **Verify context**: Ensure correct context is used

4. **Add constraints**: Use options to guide the response

## Performance Issues

### Slow Response Times

**Solutions:**

1. **Enable caching**:
   ```javascript
   const cache = new MCPCache(client, 300000);
   ```

2. **Reduce context size**: Only include relevant files

3. **Use connection pooling**: Reuse connections

4. **Monitor network latency**: Check your connection speed

### High Memory Usage

**Solutions:**

1. **Limit concurrent requests**:
   ```javascript
   const pLimit = require('p-limit');
   const limit = pLimit(3); // Max 3 concurrent
   ```

2. **Clean up unused contexts**:
   ```javascript
   await client.deleteContext(oldContextId);
   ```

3. **Stream large responses**: Don't load everything into memory

4. **Use pagination**: For large result sets

## Build and Deployment Issues

### Jekyll Build Failures

**Error**: `Configuration file: none`

**Solution**: Ensure `_config.yml` exists in root directory

**Error**: `Liquid Exception: ... in ...`

**Solution**: Check for syntax errors in markdown files

### GitHub Pages Not Updating

**Solutions:**

1. Check GitHub Actions status
2. Verify branch is set to `main` in settings
3. Clear browser cache
4. Wait a few minutes for deployment

## Development Issues

### Local Server Won't Start

**Error**: `Could not find gem 'github-pages'`

**Solution**:
```bash
bundle install
```

**Error**: `Address already in use - bind(2)`

**Solution**:
```bash
# Kill the process using port 4000
lsof -ti:4000 | xargs kill -9

# Or use a different port
bundle exec jekyll serve --port 4001
```

### Changes Not Reflecting

**Solutions:**

1. **Hard refresh**: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)

2. **Restart Jekyll**:
   ```bash
   Ctrl+C
   bundle exec jekyll serve
   ```

3. **Clear Jekyll cache**:
   ```bash
   bundle exec jekyll clean
   bundle exec jekyll serve
   ```

## SDK-Specific Issues

### TypeScript Type Errors

**Solution**: Ensure type definitions are installed:
```bash
npm install --save-dev @types/node
```

### Import/Require Errors

**Solution**: Check module system compatibility:
```javascript
// CommonJS
const { MCPClient } = require('@modelcontextprotocol/sdk');

// ES Modules
import { MCPClient } from '@modelcontextprotocol/sdk';
```

## Getting More Help

If you're still experiencing issues:

1. **Check the logs**: Enable debug logging
   ```javascript
   const client = new MCPClient({
     debug: true
   });
   ```

2. **Search existing issues**: [GitHub Issues](https://github.com/jmanhype/mcp-documentation/issues)

3. **Create a new issue**: Include:
   - Error message
   - Code snippet
   - Environment details
   - Steps to reproduce

4. **Join the community**: Discord/Forum links

## Useful Commands

```bash
# Check Jekyll version
bundle exec jekyll --version

# Validate configuration
bundle exec jekyll doctor

# Build site without serving
bundle exec jekyll build

# Serve with drafts
bundle exec jekyll serve --drafts

# Verbose output
bundle exec jekyll serve --verbose
```

## Debug Checklist

- [ ] API key is correctly set
- [ ] Endpoint URL is correct
- [ ] Network connection is stable
- [ ] Context size is within limits
- [ ] Rate limits are not exceeded
- [ ] Dependencies are up to date
- [ ] Configuration is valid
- [ ] Error logs have been reviewed

---

*Can't find your issue? Please [open a new issue](https://github.com/jmanhype/mcp-documentation/issues) with details.*