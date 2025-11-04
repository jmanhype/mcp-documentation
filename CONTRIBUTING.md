# Contributing to MCP Documentation

Thank you for your interest in contributing to the Model Context Protocol documentation! This guide will help you get started.

## 🎯 Ways to Contribute

- **Improve existing documentation**: Fix typos, clarify explanations, add examples
- **Add new content**: Write new guides, tutorials, or API documentation
- **Report issues**: Found a problem? Let us know!
- **Review pull requests**: Help review and improve others' contributions
- **Suggest improvements**: Share ideas for making the docs better

## 🚀 Getting Started

### Prerequisites

- Git installed on your machine
- Ruby 3.1 or higher
- Bundler gem
- A GitHub account

### Setting Up Your Development Environment

1. **Fork the repository**
   - Visit https://github.com/jmanhype/mcp-documentation
   - Click "Fork" in the top right

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/mcp-documentation.git
   cd mcp-documentation
   ```

3. **Add upstream remote**
   ```bash
   git remote add upstream https://github.com/jmanhype/mcp-documentation.git
   ```

4. **Install dependencies**
   ```bash
   bundle install
   ```

5. **Run the site locally**
   ```bash
   bundle exec jekyll serve
   ```

   The site will be available at http://localhost:4000/mcp-documentation

## 📝 Making Changes

### Creating a New Branch

Always create a new branch for your changes:

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

Branch naming conventions:
- `feature/` - New content or features
- `fix/` - Bug fixes or corrections
- `docs/` - Documentation improvements
- `style/` - Formatting, typos, etc.

### Writing Documentation

#### File Structure

```
mcp-documentation/
├── docs/                  # Documentation pages
│   ├── getting-started.md
│   ├── api-reference.md
│   └── ...
├── index.md              # Homepage
├── _config.yml           # Jekyll configuration
└── README.md             # Repository readme
```

#### Markdown Guidelines

1. **Front Matter**: All pages must include YAML front matter:
   ```yaml
   ---
   layout: default
   title: Your Page Title
   nav_order: 2
   ---
   ```

2. **Headers**: Use proper heading hierarchy:
   ```markdown
   # Main Title (H1) - One per page
   ## Section (H2)
   ### Subsection (H3)
   ```

3. **Code Blocks**: Always specify the language:
   ````markdown
   ```javascript
   const example = 'code';
   ```
   ````

4. **Links**: Use relative links for internal pages:
   ```markdown
   [API Reference](./api-reference.md)
   ```

5. **Images**: Store images in an `assets/images/` directory:
   ```markdown
   ![Alt text](../assets/images/example.png)
   ```

#### Style Guide

- **Tone**: Clear, friendly, and professional
- **Voice**: Use second person ("you") when addressing readers
- **Tense**: Use present tense
- **Acronyms**: Spell out on first use: "Model Context Protocol (MCP)"
- **Code**: Use inline `code` for short references, blocks for examples
- **Lists**: Use bullet points for unordered lists, numbers for sequential steps

#### Content Guidelines

**DO:**
- ✅ Be concise and clear
- ✅ Include practical examples
- ✅ Test all code snippets
- ✅ Update the table of contents if needed
- ✅ Check spelling and grammar
- ✅ Consider the reader's experience level

**DON'T:**
- ❌ Use jargon without explanation
- ❌ Include untested code examples
- ❌ Make assumptions about reader knowledge
- ❌ Write overly long paragraphs
- ❌ Forget to update navigation

### Testing Your Changes

Before submitting, always:

1. **Build the site locally**:
   ```bash
   bundle exec jekyll build
   ```

2. **Check for errors**: Review the build output for warnings or errors

3. **Preview in browser**: Navigate to http://localhost:4000/mcp-documentation

4. **Test all links**: Ensure internal and external links work

5. **Check mobile view**: Verify responsiveness on different screen sizes

### Committing Your Changes

1. **Stage your changes**:
   ```bash
   git add .
   ```

2. **Commit with a clear message**:
   ```bash
   git commit -m "Add: Getting started tutorial"
   ```

   Commit message format:
   - `Add:` - New content
   - `Update:` - Changes to existing content
   - `Fix:` - Bug fixes or corrections
   - `Remove:` - Removed content
   - `Refactor:` - Restructuring without changing content

3. **Push to your fork**:
   ```bash
   git push origin your-branch-name
   ```

## 🔄 Submitting a Pull Request

1. **Push your changes** to your fork (see above)

2. **Create a pull request**:
   - Go to the original repository
   - Click "Pull Requests" → "New Pull Request"
   - Click "compare across forks"
   - Select your fork and branch
   - Click "Create Pull Request"

3. **Fill out the PR template**:
   - **Title**: Clear, concise description
   - **Description**: Explain what you changed and why
   - **Related issues**: Link any related issues (#123)
   - **Screenshots**: Include if relevant
   - **Checklist**: Complete the checklist

4. **Wait for review**:
   - Maintainers will review your PR
   - Address any requested changes
   - Once approved, your PR will be merged!

### Pull Request Checklist

- [ ] I have tested my changes locally
- [ ] My code follows the style guidelines
- [ ] I have added/updated documentation as needed
- [ ] All links work correctly
- [ ] No spelling or grammar errors
- [ ] Images are optimized and properly referenced
- [ ] Navigation is updated if needed
- [ ] The site builds without errors

## 🐛 Reporting Issues

Found a problem? Let us know!

### Before Submitting an Issue

1. **Search existing issues**: Someone may have already reported it
2. **Check the documentation**: Maybe it's already addressed
3. **Reproduce the issue**: Make sure it's consistent

### Creating a Good Issue

Include:
- **Clear title**: Descriptive and specific
- **Description**: What's wrong and what you expected
- **Steps to reproduce**: How to recreate the issue
- **Screenshots**: If applicable
- **Environment**: Browser, OS, etc.
- **Suggestions**: Ideas for fixing it (optional)

## 💡 Suggesting Enhancements

Have an idea? We'd love to hear it!

1. **Check existing suggestions**: See if someone already proposed it
2. **Open an issue**: Use the "enhancement" label
3. **Describe your idea**: What and why
4. **Explain the benefits**: How it helps users
5. **Consider alternatives**: Other approaches

## 👥 Code Review Process

All contributions go through code review:

1. **Automated checks**: CI/CD runs builds and tests
2. **Maintainer review**: A maintainer reviews your changes
3. **Feedback**: You may receive suggestions for improvements
4. **Approval**: Once approved, your PR is merged
5. **Deployment**: Changes go live on the next deployment

### Review Criteria

Reviewers check for:
- Accuracy and correctness
- Clarity and readability
- Completeness
- Consistency with existing docs
- Working links and code examples
- Proper formatting
- No spelling/grammar errors

## 🎨 Style and Formatting

### Markdown Best Practices

```markdown
# Correct Heading Hierarchy

Use proper heading levels - don't skip levels.

## Good Example

Content here.

### Subsection

More content.

## Code Examples

Always include language identifiers:

```javascript
// Good - specified language
const example = true;
```

\`\`\`
// Bad - no language specified
const example = false;
\`\`\`

## Lists

Use consistent formatting:

- Item one
- Item two
  - Nested item
  - Another nested item
- Item three
```

### Writing Style

- **Active voice**: "The client sends a request" (not "A request is sent")
- **Present tense**: "The function returns..." (not "will return")
- **Concise**: Remove unnecessary words
- **Consistent**: Use the same terms throughout
- **Inclusive**: Use inclusive language

## 🤝 Community Guidelines

### Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Focus on constructive feedback
- Assume good intentions
- Help others learn and grow

### Getting Help

Need help? Here's how:

- **Documentation**: Check the docs first
- **Issues**: Search existing issues
- **Discussions**: Use GitHub Discussions for questions
- **Discord**: Join our community chat (if available)

## 📜 License

By contributing, you agree that your contributions will be licensed under the same license as the project (MIT License).

## 🙏 Recognition

Contributors are recognized in several ways:
- Listed in the repository contributors
- Mentioned in release notes for significant contributions
- Credit in the documentation where appropriate

## 📞 Contact

Questions about contributing?
- Open an issue with the "question" label
- Reach out to maintainers: @jmanhype

---

Thank you for contributing to MCP Documentation! Your efforts help developers around the world. 🚀
