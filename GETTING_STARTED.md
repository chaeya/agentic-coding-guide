# Getting Started - Dual-Provider Agentic Coding

## Quick Start (5 Minutes)

### 1. Choose Your Project Template
```bash
cd /home/hamonikr/workspaces/agentic-coding-guide/templates
ls -la  # See available templates

# Copy template to your project
cp -r c-cpp-project /path/to/your/project        # For C/C++ projects
cp -r javascript-node /path/to/your/project      # For Node.js projects  
cp -r python-project /path/to/your/project       # For Python projects
cp -r web-frontend /path/to/your/project         # For frontend projects
```

### 2. Customize Configuration
```bash
cd /path/to/your/project

# Edit project-specific settings
nano .claude/settings.json  # Permissions and auto-approval
nano CLAUDE.md              # Implementation agent configuration  
nano GEMINI.md               # Analysis agent configuration
```

### 3. Test Integration
```bash
# Verify configuration
scripts/health-check.sh

# Test collaboration
claude "analyze this project structure and suggest first development task"
gemini "review project setup: $(ls -la)"
```

### 4. Start Collaborative Development
```bash
# Example: Analyze existing code
gemini "Context: [your project type]
Scope: $(find src/ -name '*.js' | head -3 | xargs cat)
Focus: code quality
Task: Identify improvement opportunities"

# Implement suggestions
claude "implement the improvements suggested by Gemini"
```

## Project Templates Overview

| Template | Best For | Key Features |
|----------|----------|--------------|
| **c-cpp-project** | Systems programming, libraries | Memory analysis, build system integration, Valgrind support |
| **javascript-node** | Web APIs, Node.js apps | Package management, bundling, testing frameworks |
| **python-project** | Data science, web apps | Virtual environments, package management, Jupyter support |
| **web-frontend** | React, Vue, Angular apps | Component optimization, accessibility, performance |

## Configuration Hierarchy

```
User Global Settings
├── ~/.claude/settings.json
├── ~/CLAUDE.md
└── ~/GEMINI.md
    ↓
Project Settings (Higher Priority)
├── .claude/settings.json
├── CLAUDE.md
└── GEMINI.md
    ↓
Local Overrides
└── .claude/settings.local.json
```

## Common Workflow Patterns

### Pattern 1: Feature Development
```bash
# 1. Planning phase
gemini "plan feature implementation: [requirements]"

# 2. Implementation phase
claude "implement feature based on Gemini's plan"

# 3. Review phase
gemini "review implementation: $(git diff --cached)"

# 4. Optimization phase
claude "optimize code based on Gemini's review"
```

### Pattern 2: Code Refactoring
```bash
# 1. Identify candidates
claude "find code that needs refactoring: $(find src/ -name '*.js' -exec wc -l {} + | sort -rn | head -5)"

# 2. Analysis
gemini "analyze refactoring opportunities: $(cat src/large-file.js)"

# 3. Implementation
claude "refactor code using patterns suggested by Gemini"

# 4. Validation
gemini "validate refactoring results: $(git diff HEAD~1)"
```

### Pattern 3: Performance Optimization
```bash
# 1. Baseline measurement
claude "run performance benchmarks and collect baseline metrics"

# 2. Analysis
gemini "identify performance bottlenecks: $(cat profiling-output.txt)"

# 3. Optimization
claude "implement performance optimizations suggested by Gemini"

# 4. Validation
claude "run benchmarks and compare performance improvements"
```

## Best Practices Checklist

### Before Starting
- [ ] Install Claude Code and Gemini CLI
- [ ] Configure API authentication
- [ ] Choose appropriate project template
- [ ] Customize configuration for your project structure
- [ ] Run health check to verify setup

### During Development
- [ ] Use English for all AI communications (saves tokens)
- [ ] Delegate analysis of large/complex code to Gemini
- [ ] Let Claude handle all file operations and builds
- [ ] Request validation after significant changes
- [ ] Batch related questions together

### After Implementation
- [ ] Run tests and build verification
- [ ] Request final code review from Gemini
- [ ] Document any custom collaboration patterns
- [ ] Update project configuration based on learnings

## Token Optimization Tips

### Efficient Gemini Requests
```bash
# ✅ Good: Focused and specific
gemini "Context: React performance
Scope: $(sed -n '/function Component/,/^}/p' src/Component.jsx)
Focus: re-rendering optimization
Task: Identify unnecessary renders and suggest fixes"

# ❌ Bad: Too broad and vague  
gemini "make my React app faster: $(find src/ -name '*.jsx' -exec cat {} \;)"
```

### Batch Processing
```bash
# ✅ Good: Multiple analyses in one request
gemini "Multi-part code review:
Part 1 - Security: $(cat src/auth.js)
Part 2 - Performance: $(cat src/api.js)  
Part 3 - Architecture: $(ls -la src/)"

# ❌ Bad: Separate requests
gemini "review security: $(cat src/auth.js)"
gemini "review performance: $(cat src/api.js)"
gemini "review architecture: $(ls -la src/)"
```

## Project Structure Example

```
your-project/
├── .claude/
│   ├── settings.json          # Permissions and auto-approval
│   └── settings.local.json    # Personal overrides (optional)
├── CLAUDE.md                  # Implementation agent config
├── GEMINI.md                  # Analysis agent config
├── src/                       # Your source code
├── test/                      # Your tests
├── scripts/
│   └── health-check.sh        # Configuration validator
└── README.md
```

## Troubleshooting Quick Fixes

### Common Issues
| Issue | Quick Fix |
|-------|-----------|
| Permission denied | Add command to `allow` array in `.claude/settings.json` |
| Gemini auth failed | Run `gemini auth login` |
| Configuration ignored | Check file locations and syntax |
| Timeouts | Increase timeout in settings or break down requests |
| Token limits | Use more focused, smaller requests |

### Debug Commands
```bash
# Test basic functionality
claude --version && gemini --version

# Check configuration
cat .claude/settings.json | jq .
head -20 CLAUDE.md GEMINI.md

# Test APIs
claude "ping" && echo "ping" | gemini

# Run health check
bash scripts/health-check.sh
```

## Success Metrics

Track your improvements:
- **Development Speed**: Time to complete features
- **Code Quality**: Static analysis scores, test coverage  
- **Bug Reduction**: Issues found in review vs production
- **Learning**: New patterns and techniques discovered

## Next Steps

1. **Start Small**: Begin with simple refactoring or code review tasks
2. **Iterate**: Refine your collaboration patterns based on results
3. **Customize**: Adapt templates to your specific project needs
4. **Share**: Contribute your improvements back to the guide
5. **Scale**: Apply patterns to larger, more complex projects

## Community and Support

- **Documentation**: Full guides in `docs/` directory
- **Templates**: Project-specific templates in `templates/` directory  
- **Examples**: Real-world case studies in `examples/` directory
- **Issues**: Report problems or suggest improvements via GitHub

## Advanced Usage

Once comfortable with basics:
- Create custom project templates
- Integrate with CI/CD pipelines
- Develop automated quality gates
- Build custom analysis scripts
- Contribute to community templates

---

**Ready to start?** Choose a template, customize it for your project, and begin collaborative development! 

The combination of Claude's implementation capabilities and Gemini's analytical insights will transform your development workflow.