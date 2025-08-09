# Setup Guide - Dual-Provider Agentic Coding

## Prerequisites

### Required Software
```bash
# Claude Code (official CLI)
curl -fsSL https://claude.ai/install.sh | sh

# Gemini CLI
npm install -g @google/generative-ai-cli
# OR
pip install google-generativeai

# Development Tools
git --version     # Version control
make --version    # Build automation (for C/C++)
node --version    # JavaScript runtime
python3 --version # Python interpreter
```

### API Keys and Authentication
```bash
# Configure Claude Code
claude auth login

# Configure Gemini
export GEMINI_API_KEY="your-api-key-here"
# OR
gemini auth login
```

## Global Configuration

### 1. User-Level Claude Settings
```bash
mkdir -p ~/.claude
```

Create `~/.claude/settings.json`:
```json
{
  "permissions": {
    "allow": [
      "Read(*)",
      "Bash(git*)",
      "Bash(ls*)",
      "Bash(find*)",
      "Bash(grep*)"
    ],
    "deny": [
      "Bash(rm -rf*)",
      "Bash(sudo*)",
      "Write(/etc/*)",
      "Edit(/etc/*)"
    ]
  },
  "global_config": {
    "backup_before_edit": true,
    "max_file_size_mb": 10,
    "timeout_ms": 300000
  }
}
```

### 2. Global Collaboration Rules
Create `~/CLAUDE.md`:
```markdown
# Global Claude Code Configuration

## Universal Collaboration Protocol
- Always use English for AI communication (token efficiency)
- Request Gemini analysis for files >1000 lines
- Auto-approve safe read operations
- Require confirmation for system modifications

## Standard Workflow
1. Analysis (delegate to Gemini if complex)
2. Implementation (Claude handles)
3. Validation (Gemini review)
4. Integration (Claude finalizes)

## Token Optimization
- Batch related questions
- Provide minimal but sufficient context
- Use structured request formats
- Avoid redundant explanations
```

## Project Setup Workflow

### Step 1: Initialize Project Structure
```bash
# Create project directory
mkdir my-agentic-project && cd my-agentic-project

# Initialize version control
git init

# Create Claude configuration directory
mkdir .claude
```

### Step 2: Choose Configuration Template
```bash
# Copy appropriate template from guide
cp /home/hamonikr/workspaces/agentic-coding-guide/templates/[project-type]/* .
```

### Step 3: Customize Project Settings

#### `.claude/settings.json` Configuration
```json
{
  "permissions": {
    "allow": [
      "Bash(npm*)",           // Node.js projects
      "Bash(pip*)",           // Python projects  
      "Bash(make*)",          // C/C++ projects
      "Bash(cargo*)",         // Rust projects
      "Bash(git*)",
      "Read(*)",
      "Write(src/*)",
      "Write(lib/*)",
      "Write(test/*)",
      "Edit(*.js)",
      "Edit(*.py)",
      "Edit(*.c)",
      "Edit(*.h)",
      "Edit(*.rs)",
      "MultiEdit(*)",
      "Bash(gemini*)"
    ],
    "deny": [
      "Bash(rm -rf /)",
      "Write(/etc/*)",
      "Write(/var/*)",
      "Write(/usr/*)"
    ]
  },
  "auto_approve": {
    "tool_calls": [
      "Read(*)",
      "Bash(git status)",
      "Bash(git diff)",
      "LS(*)",
      "Grep(*)",
      "Glob(*)"
    ]
  }
}
```

#### `CLAUDE.md` Project Configuration
```markdown
# Project: [Your Project Name]

## Overview
Brief description of project purpose and architecture

## Role: Primary Implementation Agent
Claude handles:
- File operations and code modifications
- Build system management
- Testing and validation
- Version control operations

## Auto-Approved Operations
- Safe read operations
- Standard build commands
- Version control status checks
- Code analysis tools

## Collaboration Protocol with Gemini
- Delegate analysis of complex algorithms
- Request architecture review for major changes
- Use Gemini for performance optimization suggestions
- Validate security implications with Gemini

## Build Commands
```bash
# Project-specific build commands
npm run build    # Node.js
python setup.py build  # Python
make            # C/C++
cargo build     # Rust
```

## Quality Standards
- Follow project coding style
- Maintain test coverage >80%
- Document public APIs
- Use proper error handling
```

#### `GEMINI.md` Analysis Configuration
```markdown
# Gemini AI Configuration for [Project Name]

## Role: Code Analysis & Architecture Consultant
Specialized in:
- Large-scale code analysis
- Performance optimization
- Security vulnerability assessment
- Architecture design review

## Project Context
- **Language**: [Primary language]
- **Framework**: [If applicable]
- **Architecture**: [Brief description]

## Analysis Focus Areas
1. **Performance**: Algorithm efficiency, resource usage
2. **Security**: Vulnerability assessment, best practices
3. **Architecture**: Design patterns, modularity
4. **Quality**: Code maintainability, testing

## Communication Protocol
### Request Format
```
Context: [Brief project context]
Scope: [Specific files/modules]
Focus: [performance|security|architecture|refactoring]
Task: [Specific analysis request]
```

### Response Format
- Analysis Summary
- Detailed Findings  
- Implementation Recommendations
- Risk Assessment
```

### Step 4: Verify Configuration
```bash
# Test Claude configuration
claude "verify project configuration and list auto-approved operations"

# Test Gemini integration
echo "Test Gemini integration: analyze project structure" | gemini

# Verify file permissions
ls -la .claude/
cat CLAUDE.md | head -20
cat GEMINI.md | head -20
```

## Environment-Specific Setup

### Development Environment
```bash
# Enable debug mode
export CLAUDE_DEBUG=true
export GEMINI_DEBUG=true

# Set development-friendly timeouts
export CLAUDE_TIMEOUT=600000  # 10 minutes
```

### Production Environment  
```bash
# Disable debug mode
unset CLAUDE_DEBUG GEMINI_DEBUG

# Use standard timeouts
export CLAUDE_TIMEOUT=120000  # 2 minutes

# Enable strict mode
export CLAUDE_STRICT_MODE=true
```

### CI/CD Integration
```yaml
# .github/workflows/agentic-review.yml
name: AI Code Review
on: [pull_request]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Setup Claude
      run: curl -fsSL https://claude.ai/install.sh | sh
    - name: Setup Gemini
      run: npm install -g @google/generative-ai-cli
    - name: AI Code Review
      run: |
        gemini "Review pull request changes: $(git diff origin/main)"
        claude "Implement suggested improvements"
      env:
        CLAUDE_API_KEY: ${{ secrets.CLAUDE_API_KEY }}
        GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

## Configuration Validation

### Health Check Script
Create `scripts/health-check.sh`:
```bash
#!/bin/bash

echo "=== Dual-Provider Setup Health Check ==="

# Check Claude installation
if command -v claude &> /dev/null; then
    echo "✓ Claude Code installed: $(claude --version)"
else
    echo "✗ Claude Code not found"
fi

# Check Gemini installation
if command -v gemini &> /dev/null; then
    echo "✓ Gemini CLI installed: $(gemini --version)"
else
    echo "✗ Gemini CLI not found" 
fi

# Check configuration files
if [ -f ".claude/settings.json" ]; then
    echo "✓ Claude settings found"
else
    echo "✗ Claude settings missing"
fi

if [ -f "CLAUDE.md" ]; then
    echo "✓ Claude configuration found"
else
    echo "✗ Claude configuration missing"
fi

if [ -f "GEMINI.md" ]; then
    echo "✓ Gemini configuration found"
else
    echo "✗ Gemini configuration missing"
fi

# Test API connectivity
echo "Testing API connectivity..."
claude "ping" && echo "✓ Claude API connected" || echo "✗ Claude API failed"
echo "test connection" | gemini && echo "✓ Gemini API connected" || echo "✗ Gemini API failed"

echo "=== Health Check Complete ==="
```

### Configuration Validator
Create `scripts/validate-config.py`:
```python
#!/usr/bin/env python3
import json
import os

def validate_claude_settings():
    """Validate Claude settings.json format"""
    if not os.path.exists('.claude/settings.json'):
        print("❌ Missing .claude/settings.json")
        return False
    
    try:
        with open('.claude/settings.json') as f:
            settings = json.load(f)
        
        required_keys = ['permissions', 'auto_approve']
        for key in required_keys:
            if key not in settings:
                print(f"❌ Missing required key: {key}")
                return False
        
        print("✅ Claude settings valid")
        return True
    except json.JSONDecodeError as e:
        print(f"❌ Invalid JSON in settings: {e}")
        return False

def validate_markdown_configs():
    """Validate CLAUDE.md and GEMINI.md exist and have content"""
    configs = ['CLAUDE.md', 'GEMINI.md']
    for config in configs:
        if not os.path.exists(config):
            print(f"❌ Missing {config}")
            return False
        
        with open(config) as f:
            content = f.read()
            if len(content) < 100:  # Minimal content check
                print(f"❌ {config} appears incomplete")
                return False
    
    print("✅ Markdown configurations valid")
    return True

if __name__ == "__main__":
    print("🔍 Validating agentic coding configuration...")
    
    claude_ok = validate_claude_settings()
    markdown_ok = validate_markdown_configs()
    
    if claude_ok and markdown_ok:
        print("🎉 Configuration validation passed!")
    else:
        print("💥 Configuration validation failed!")
        exit(1)
```

## Troubleshooting Common Issues

### Issue: Claude permissions denied
```bash
# Check current permissions
claude config list

# Fix: Update settings.json to allow required operations
# Add missing permissions to "allow" array
```

### Issue: Gemini API authentication failed  
```bash
# Re-authenticate
gemini auth login

# Or set API key manually
export GEMINI_API_KEY="your-key-here"
```

### Issue: Configuration not being loaded
```bash
# Check file locations
ls -la .claude/
ls -la CLAUDE.md GEMINI.md

# Verify Claude is reading project config
claude "show current configuration"
```

### Issue: Timeout errors
```bash
# Increase timeout in settings.json
{
  "tool_restrictions": {
    "Bash": {
      "timeout_ms": 600000
    }
  }
}
```

## Next Steps

1. **Choose a Template**: Navigate to `templates/` directory
2. **Customize Configuration**: Adapt settings for your project type
3. **Test Integration**: Run health check and validate setup  
4. **Start Development**: Begin with a simple collaborative task

---

**Need Help?** Check `troubleshooting.md` for common issues and solutions.