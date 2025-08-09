# Best Practices - Dual-Provider Agentic Coding

## Core Principles

### 1. **Clear Role Separation** 🎯
**Claude Code**: Implementation Agent
- File operations (read, write, edit)
- Build system execution
- Version control management
- Testing and deployment

**Gemini AI**: Analysis Consultant  
- Code architecture review
- Performance optimization analysis
- Security vulnerability assessment
- Large-scale codebase understanding

### 2. **Token Efficiency** 💰
- **Use English**: Saves 30-50% tokens compared to other languages
- **Batch Requests**: Group related questions together
- **Focused Context**: Provide only necessary information
- **Structured Queries**: Use consistent request formats

### 3. **Progressive Complexity** 📈
Start simple → Add complexity → Optimize workflow

```mermaid
graph LR
    A[Simple Tasks] --> B[Multi-step Operations]
    B --> C[Complex Workflows]
    C --> D[Automated Pipelines]
```

## Workflow Patterns

### Pattern 1: Analysis-First Development
**When to use**: New features, architecture changes, performance optimization

```bash
# Step 1: Gemini analyzes requirements
gemini "Context: [project type]
Scope: [feature/module]  
Focus: architecture
Task: Design approach for [specific feature]"

# Step 2: Claude implements based on analysis
# (Claude reads Gemini's response and implements)

# Step 3: Gemini validates implementation
gemini "Context: [project type]
Scope: $(git diff HEAD~1)
Focus: code quality
Task: Review implementation for correctness and best practices"
```

**Example Output Flow**:
```
Gemini: "Use Factory pattern with dependency injection..."
Claude: Creates factories, interfaces, implementations
Gemini: "Implementation looks good, consider adding error handling..."
Claude: Adds error handling and tests
```

### Pattern 2: Iterative Refinement
**When to use**: Code refactoring, optimization, bug fixing

```bash
# Initial implementation
claude "implement basic feature X"

# Iterative improvement loop
for i in {1..3}; do
    gemini "analyze current implementation and suggest improvements: $(cat src/feature-x.js)"
    claude "implement suggested improvements"
done

# Final validation
gemini "final code review and approval: $(git diff --cached)"
```

### Pattern 3: Parallel Processing
**When to use**: Large projects, multiple independent tasks

```bash
# Simultaneously: 
# - Claude works on implementation
# - Gemini analyzes related code for integration points

claude "implement user authentication module" &
gemini "analyze existing codebase for auth integration points: $(find . -name '*.js')" &

wait  # Wait for both to complete
# Then integrate results
```

### Pattern 4: Domain-Specific Collaboration
**When to use**: Specialized technical domains

```bash
# Security Review Pattern
claude "implement user input validation"
gemini "security audit: check for injection vulnerabilities, XSS, etc."
claude "implement security improvements based on audit"

# Performance Optimization Pattern  
claude "implement feature with basic functionality"
gemini "performance analysis: identify bottlenecks and optimization opportunities"
claude "implement performance optimizations"

# Architecture Review Pattern
claude "create initial module structure"
gemini "architecture review: evaluate design patterns and suggest improvements"  
claude "refactor based on architectural recommendations"
```

## Communication Standards

### Effective Gemini Queries

#### ✅ Good Examples
```bash
# Structured and specific
gemini "Context: Node.js REST API
Scope: authentication middleware
Focus: security  
Task: Review JWT implementation for vulnerabilities"

# Clear scope with code sample
gemini "Context: React component optimization
Scope: $(cat components/UserList.jsx)
Focus: performance
Task: Identify re-rendering issues and suggest optimizations"

# Architectural guidance
gemini "Context: Microservices architecture
Scope: user service and order service integration
Focus: architecture
Task: Design event-driven communication pattern"
```

#### ❌ Poor Examples
```bash
# Too vague
gemini "make my code better"

# No context
gemini "fix this bug: $(cat file.js)"

# Too broad scope
gemini "review my entire application: $(find . -name '*.js' -exec cat {} \;)"
```

### Effective Claude Instructions

#### ✅ Good Examples
```bash
# Clear implementation request
"Implement the factory pattern suggested by Gemini for the user authentication system"

# Specific refactoring task
"Refactor the switch statement in payment.js to use the dispatch table pattern"

# Build and test workflow
"Run the test suite, fix any failing tests, then build the production bundle"
```

#### ❌ Poor Examples
```bash
# Too ambiguous
"Make the code better"

# Conflicting instructions
"Make it fast but also add lots of features"

# Incomplete requirements
"Build a login system" (no specifications)
```

## Token Optimization Strategies

### 1. **Request Batching**
Instead of:
```bash
gemini "what's wrong with function A?"
gemini "what's wrong with function B?"  
gemini "what's wrong with function C?"
```

Do this:
```bash
gemini "Code review for functions A, B, C:
Function A: $(sed -n '10,30p' file.js)
Function B: $(sed -n '45,65p' file.js)  
Function C: $(sed -n '80,100p' file.js)
Focus: identify bugs and improvement opportunities"
```

### 2. **Context Minimization**
Instead of:
```bash
gemini "analyze this entire file: $(cat large-file.js)"
```

Do this:
```bash
# Extract relevant sections only
gemini "analyze authentication logic: $(sed -n '/function authenticate/,/^}/p' file.js)"
```

### 3. **Response Filtering**
```bash
# Request specific output format to avoid verbose responses
gemini "Provide concise bullet points only - no explanations:
- Security issues in: $(cat auth.js)
- Performance issues in: $(cat auth.js)
- Architecture issues in: $(cat auth.js)"
```

### 4. **Progressive Context Building**
```bash
# Start with overview
gemini "High-level architecture review: $(ls -la src/)"

# Then drill down based on findings
gemini "Detailed analysis of identified concern: $(cat src/problematic-module.js)"
```

## Quality Assurance Patterns

### Pre-Implementation Review
```bash
# Before writing code
gemini "Context: [project]
Scope: [feature requirements]
Focus: architecture
Task: Design review - identify potential issues before implementation"

# Then implement with guidance
claude "implement [feature] using the architecture pattern suggested by Gemini"
```

### Post-Implementation Validation
```bash
# After implementation
claude "run test suite and static analysis"
gemini "Context: [project]
Scope: $(git diff --cached)  
Focus: code quality
Task: Review implementation for correctness and maintainability"

# Address findings
claude "fix issues identified in Gemini's review"
```

### Continuous Quality Monitoring
```bash
# Regular codebase health checks
gemini "Context: [project]  
Scope: $(git log --oneline -10)
Focus: technical debt
Task: Identify accumulating technical debt and refactoring opportunities"
```

## Error Handling and Recovery

### When Gemini Analysis Fails
```bash
# Fallback to Claude's built-in analysis
claude "analyze the code structure and identify potential issues in: $(cat problematic-file.js)"

# Break down complex analysis into smaller parts
gemini "Focus only on security: $(head -50 file.js)"
gemini "Focus only on performance: $(head -50 file.js)"
```

### When Claude Implementation Fails
```bash
# Use Gemini to debug the issue
gemini "Context: Implementation error
Scope: $(cat error.log)
Focus: debugging
Task: Identify root cause and suggest solution"

# Then retry with Gemini's guidance
claude "retry implementation using the debugging suggestions from Gemini"
```

### Configuration Issues
```bash
# Validate configuration
claude "validate project configuration and permissions"

# Test basic functionality
echo "test basic functionality" | gemini
claude "test file operations with current permissions"
```

## Performance Optimization

### Minimize API Calls
```bash
# Batch multiple analyses
gemini "Multi-part analysis:
Part 1 - Security review: $(cat auth.js)
Part 2 - Performance review: $(cat db.js)  
Part 3 - Architecture review: $(ls -la src/)
Provide structured response with clear sections"
```

### Cache Frequently Used Analyses  
```bash
# Save common analyses to files
gemini "Create comprehensive style guide for this project" > PROJECT_STYLE_GUIDE.md
gemini "Create architecture documentation" > ARCHITECTURE.md

# Reference cached content
claude "implement new feature following the style guide in PROJECT_STYLE_GUIDE.md"
```

### Use Local Processing When Possible
```bash
# Use local tools for simple operations
find . -name "*.js" -exec grep -l "TODO" {} \;
wc -l src/*.js | sort -rn

# Reserve AI for complex analysis
gemini "prioritize these TODO items: $(grep -r "TODO" src/)"
```

## Project-Specific Optimizations

### For Large Codebases (>10k lines)
- Use directory-based analysis: `$(find module/ -name "*.js" | head -5 | xargs cat)`
- Focus on changed files: `$(git diff --name-only HEAD~1 | xargs cat)`
- Implement caching for repeated analyses

### For Performance-Critical Applications
- Regular performance profiling with Gemini
- Automated performance regression detection
- Hot-path optimization recommendations

### For Security-Sensitive Projects
- Mandatory security reviews for all changes
- Automated vulnerability scanning integration
- Regular security architecture reviews

## Metrics and Monitoring

### Development Velocity Metrics
```bash
# Track implementation speed
time claude "implement feature X"

# Measure analysis efficiency  
time gemini "analyze module Y"

# Overall workflow timing
time ./scripts/full-development-cycle.sh
```

### Quality Metrics
```bash
# Code coverage after AI-assisted development
npm run coverage

# Static analysis scores
npm run lint
npm run security-audit

# Test pass rates
npm test
```

### Token Usage Tracking
```bash
# Monitor token consumption
echo "tokens used today: $(gemini usage)"
echo "estimated cost: $(claude usage --cost)"

# Optimize based on usage patterns
gemini "suggest ways to reduce token usage based on recent query patterns"
```

## Advanced Patterns

### Multi-Stage Workflows
```bash
# Complex feature development
stage1() { gemini "requirements analysis"; }  
stage2() { claude "initial implementation"; }
stage3() { gemini "design review"; }
stage4() { claude "implementation refinement"; }
stage5() { gemini "final validation"; }

# Execute stages sequentially with checkpoints
for stage in stage1 stage2 stage3 stage4 stage5; do
    $stage && echo "✓ $stage completed" || exit 1
done
```

### Automated Quality Gates
```bash
# Pre-commit hook example
#!/bin/bash
# .git/hooks/pre-commit

# Gemini reviews staged changes
REVIEW=$(git diff --cached | gemini "quick code review - identify critical issues only")

if echo "$REVIEW" | grep -i "critical\|error\|warning"; then
    echo "⚠️ Issues found in staged changes:"
    echo "$REVIEW"
    echo "Fix issues before committing or use --no-verify to bypass"
    exit 1
fi

echo "✓ Code review passed"
```

### Integration Testing  
```bash
# Test dual-provider workflow
test_workflow() {
    echo "Testing analysis phase..."
    gemini "test analysis: simple code review" > /tmp/gemini_test.txt
    
    echo "Testing implementation phase..."  
    claude "test implementation: create hello world function" > /tmp/claude_test.txt
    
    echo "Testing integration..."
    if [[ -s /tmp/gemini_test.txt && -s /tmp/claude_test.txt ]]; then
        echo "✓ Workflow test passed"
        return 0
    else
        echo "✗ Workflow test failed"
        return 1
    fi
}
```

## Troubleshooting Guide

### Common Issues and Solutions

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Token Limit Exceeded** | "Token limit reached" | Reduce context size, batch requests |
| **Permission Denied** | "Operation not allowed" | Update `.claude/settings.json` permissions |
| **API Rate Limiting** | "Too many requests" | Add delays, implement retry logic |
| **Context Too Large** | "Input too long" | Split analysis into smaller chunks |
| **Poor Analysis Quality** | Vague/irrelevant responses | Improve query structure and context |

### Debug Mode
```bash
# Enable verbose logging
export CLAUDE_DEBUG=true
export GEMINI_DEBUG=true

# Test with debug output
claude "debug: test permissions and configuration"
echo "debug: test gemini connectivity" | gemini
```

---

**Next**: Check out the `templates/` directory for project-specific implementations of these patterns.