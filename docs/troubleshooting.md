# Troubleshooting Guide - Dual-Provider Agentic Coding

## Common Issues and Solutions

### Configuration Issues

#### Issue: Claude permissions denied
**Symptoms:**
- "Operation not allowed" errors
- "Permission denied for tool X"
- Claude refuses to execute allowed commands

**Diagnosis:**
```bash
# Check current settings
claude config show
cat .claude/settings.json | jq .permissions

# Verify file existence and permissions
ls -la .claude/settings.json
```

**Solutions:**
```bash
# 1. Fix missing permissions
# Add required operations to "allow" array in settings.json
{
  "permissions": {
    "allow": [
      "Bash(your-command*)",
      "Read(*)",
      "Write(your-path/*)"
    ]
  }
}

# 2. Remove conflicting deny rules
# Ensure "deny" array doesn't block needed operations

# 3. Verify JSON syntax
cat .claude/settings.json | jq .
# If error, fix JSON formatting

# 4. Restart Claude session
claude "restart session and reload configuration"
```

#### Issue: CLAUDE.md or GEMINI.md not being loaded
**Symptoms:**
- AI doesn't follow project-specific guidelines
- Generic responses instead of project-aware analysis
- Missing context about project structure

**Diagnosis:**
```bash
# Check file locations
ls -la CLAUDE.md GEMINI.md
pwd

# Verify Claude is reading project config
claude "show current project configuration"
```

**Solutions:**
```bash
# 1. Ensure files are in project root
mv CLAUDE.md /path/to/project/root/
mv GEMINI.md /path/to/project/root/

# 2. Check file permissions
chmod 644 CLAUDE.md GEMINI.md

# 3. Validate file content
head -20 CLAUDE.md
grep -i "project" CLAUDE.md GEMINI.md

# 4. Force configuration reload
claude "reload project configuration from CLAUDE.md"
```

### API and Authentication Issues

#### Issue: Gemini API authentication failed
**Symptoms:**
- "Authentication failed" when calling Gemini
- "Invalid API key" errors
- Gemini commands hang or timeout

**Diagnosis:**
```bash
# Check API key configuration
echo $GEMINI_API_KEY | wc -c  # Should be >30 characters
gemini auth status

# Test basic connectivity
echo "test" | gemini
```

**Solutions:**
```bash
# 1. Set/reset API key
export GEMINI_API_KEY="your-actual-api-key-here"
# Or add to ~/.bashrc for persistence

# 2. Re-authenticate
gemini auth logout
gemini auth login

# 3. Check network connectivity
ping -c 3 generativelanguage.googleapis.com
curl -I https://generativelanguage.googleapis.com

# 4. Verify API key validity
curl -H "Authorization: Bearer $GEMINI_API_KEY" \
     https://generativelanguage.googleapis.com/v1/models
```

#### Issue: Claude Code authentication problems
**Symptoms:**
- "Authentication required" when using Claude
- Session expired errors
- Unable to execute any Claude commands

**Diagnosis:**
```bash
# Check authentication status
claude auth status
claude --version

# Test basic functionality
claude "ping"
```

**Solutions:**
```bash
# 1. Re-authenticate
claude auth logout
claude auth login

# 2. Clear authentication cache
rm -rf ~/.claude/auth
claude auth login

# 3. Check internet connectivity
ping -c 3 api.anthropic.com

# 4. Verify subscription status
claude account status
```

### Communication and Integration Issues

#### Issue: Gemini responses are cut off or incomplete
**Symptoms:**
- Analysis stops mid-sentence
- Missing recommendations or conclusions
- Truncated code examples

**Diagnosis:**
```bash
# Check input size
echo "your prompt" | wc -c  # Check if exceeds limits
echo "your prompt" | gemini --debug
```

**Solutions:**
```bash
# 1. Reduce input size
# Use file excerpts instead of entire files
gemini "analyze function: $(sed -n '10,50p' large-file.js)"

# 2. Split complex requests
gemini "Part 1 - Security analysis: $(head -100 file.js)"
gemini "Part 2 - Performance analysis: $(tail -100 file.js)"

# 3. Use more specific prompts
gemini "identify security issues only: $(cat auth.js)"

# 4. Increase timeout if supported
export GEMINI_TIMEOUT=300  # 5 minutes
```

#### Issue: Claude and Gemini give conflicting recommendations
**Symptoms:**
- Different architectural suggestions
- Contradictory optimization advice
- Conflicting security recommendations

**Diagnosis:**
```bash
# Document both recommendations
claude "explain your recommendation for [issue]" > claude_rec.txt
gemini "explain your recommendation for [issue]" > gemini_rec.txt
diff claude_rec.txt gemini_rec.txt
```

**Solutions:**
```bash
# 1. Request clarification from both
claude "explain why you recommend X over Y for [specific context]"
gemini "compare approaches X and Y for [specific context]"

# 2. Use domain expertise appropriately
# Claude: Implementation details
# Gemini: Architecture and analysis

# 3. Seek consensus
gemini "review Claude's implementation approach: $(cat claude_rec.txt)"
claude "implement the hybrid approach combining both recommendations"

# 4. Make context-specific decisions
# Choose based on project constraints and requirements
```

### Performance and Timeout Issues

#### Issue: Commands timing out
**Symptoms:**
- "Command timed out" errors
- Long-running operations fail
- Inconsistent response times

**Diagnosis:**
```bash
# Check timeout settings
grep -i timeout .claude/settings.json
echo $CLAUDE_TIMEOUT $GEMINI_TIMEOUT

# Test with simple commands
time claude "hello"
time echo "hello" | gemini
```

**Solutions:**
```bash
# 1. Increase timeout in settings.json
{
  "tool_restrictions": {
    "Bash": {
      "timeout_ms": 600000  // 10 minutes
    }
  }
}

# 2. Set environment variables
export CLAUDE_TIMEOUT=600000
export GEMINI_TIMEOUT=300

# 3. Break down large operations
# Instead of: "analyze entire codebase"
# Do: "analyze src/ directory" then "analyze lib/ directory"

# 4. Use background processing for long tasks
claude "start analysis in background" &
# Check status periodically
```

#### Issue: High token usage/costs
**Symptoms:**
- Unexpected API costs
- Frequent rate limiting
- Token limit exceeded errors

**Diagnosis:**
```bash
# Check usage patterns
claude usage --last-week
gemini usage

# Analyze request sizes
echo "your typical request" | wc -c
grep -c "gemini" ~/.bash_history
```

**Solutions:**
```bash
# 1. Optimize request size
# Use focused excerpts
gemini "security review: $(sed -n '/function login/,/^}/p' auth.js)"

# 2. Batch related questions
gemini "Multi-part analysis: security + performance + architecture"

# 3. Cache common analyses
gemini "create project style guide" > STYLE_GUIDE.md
# Reference instead of re-analyzing

# 4. Use English exclusively
# Saves 30-50% tokens compared to other languages

# 5. Implement request caching
# Save responses for similar queries
```

### Project-Specific Issues

#### Issue: Build system integration fails
**Symptoms:**
- Claude can't run build commands
- Permission denied for build tools
- Build tools not found in PATH

**Diagnosis:**
```bash
# Check build tool availability
which make cmake npm yarn
echo $PATH

# Verify permissions
ls -la package.json Makefile CMakeLists.txt 2>/dev/null
```

**Solutions:**
```bash
# 1. Install missing build tools
# For Node.js projects
npm --version || curl -fsSL https://nodejs.org/dist/latest/install.sh | sh

# For C/C++ projects  
make --version || sudo apt install build-essential

# 2. Fix PATH issues
export PATH="/usr/local/bin:$PATH"
# Add to ~/.bashrc for persistence

# 3. Update permissions in settings.json
{
  "permissions": {
    "allow": [
      "Bash(npm*)",
      "Bash(make*)", 
      "Bash(cmake*)"
    ]
  }
}

# 4. Use absolute paths if needed
claude "execute /usr/bin/make clean"
```

#### Issue: Project templates don't match actual project structure
**Symptoms:**
- Template assumes different directory structure
- Configuration doesn't match project type
- Missing project-specific tools or frameworks

**Diagnosis:**
```bash
# Compare template structure with actual project
tree -L 3 .
tree -L 3 /path/to/template

# Check project type indicators
ls package.json Cargo.toml setup.py pom.xml build.gradle 2>/dev/null
```

**Solutions:**
```bash
# 1. Customize template for your structure
# Edit CLAUDE.md and GEMINI.md to match your project
sed -i 's/src\//lib\//g' CLAUDE.md  # Example: change src to lib

# 2. Update settings.json paths
{
  "permissions": {
    "allow": [
      "Write(your-actual-src-dir/*)",
      "Edit(your-actual-src-dir/*)"
    ]
  }
}

# 3. Create hybrid configuration
# Combine multiple templates if needed
cat template1/CLAUDE.md template2/CLAUDE.md > CLAUDE.md

# 4. Document custom structure in GEMINI.md
echo "## Custom Project Structure
- Main code: /your/custom/path
- Tests: /your/test/path
- Config: /your/config/path" >> GEMINI.md
```

### Emergency Recovery Procedures

#### Complete configuration reset
```bash
# 1. Backup current configuration
mkdir ~/agentic-backup
cp -r .claude/ CLAUDE.md GEMINI.md ~/agentic-backup/ 2>/dev/null

# 2. Remove corrupted configuration
rm -rf .claude/
rm -f CLAUDE.md GEMINI.md

# 3. Copy fresh template
cp -r /home/hamonikr/workspaces/agentic-coding-guide/templates/[your-type]/* .

# 4. Restart Claude session
claude "restart and reload configuration"

# 5. Test basic functionality
claude "test configuration"
echo "test" | gemini
```

#### Session recovery
```bash
# 1. Clear all caches
rm -rf ~/.claude/cache ~/.gemini/cache 2>/dev/null

# 2. Reset authentication
claude auth logout && claude auth login
gemini auth logout && gemini auth login

# 3. Verify network connectivity
ping -c 3 api.anthropic.com
ping -c 3 generativelanguage.googleapis.com

# 4. Test with minimal commands
claude "hello"
echo "hello" | gemini
```

## Debugging Techniques

### Enable Debug Mode
```bash
# Enable verbose logging
export CLAUDE_DEBUG=true
export GEMINI_DEBUG=true
export DEBUG=*

# Run commands with debug output
claude "debug: show configuration and permissions"
echo "debug: show connection status" | gemini
```

### Systematic Diagnosis Process
```bash
# 1. Verify basic functionality
echo "Basic functionality test..."
claude --version
gemini --version

# 2. Test authentication
echo "Authentication test..."
claude auth status
gemini auth status

# 3. Test file access
echo "File access test..."
claude "read project configuration: $(cat .claude/settings.json 2>/dev/null | head -5)"

# 4. Test API connectivity
echo "API connectivity test..."
claude "ping"
echo "ping" | gemini

# 5. Test collaboration
echo "Collaboration test..."
claude "request simple analysis from Gemini"
echo "analyze this simple code: console.log('hello')" | gemini
```

### Log Analysis
```bash
# Check system logs for errors
sudo journalctl -u claude-code 2>/dev/null | tail -20
tail -20 ~/.claude/logs/* 2>/dev/null
tail -20 ~/.gemini/logs/* 2>/dev/null

# Monitor real-time logs
tail -f ~/.claude/debug.log 2>/dev/null &
tail -f ~/.gemini/debug.log 2>/dev/null &
```

## Performance Optimization

### Request Optimization
```bash
# Measure request performance
time claude "simple task"
time echo "simple task" | gemini

# Optimize request size
# Instead of sending entire file
gemini "$(cat huge-file.js)"  # SLOW

# Send focused excerpts
gemini "$(sed -n '/critical_function/,/^}/p' huge-file.js)"  # FAST
```

### Caching Strategies
```bash
# Cache expensive analyses
if [ ! -f analysis_cache.txt ]; then
    gemini "expensive analysis: $(cat large-file.js)" > analysis_cache.txt
fi
cat analysis_cache.txt

# Use cached results for similar requests
```

## Monitoring and Alerting

### Health Check Script
Create `scripts/health-check.sh`:
```bash
#!/bin/bash

echo "=== Dual-Provider Health Check ==="

# Function to check command availability
check_command() {
    if command -v "$1" &> /dev/null; then
        echo "✓ $1 available"
        return 0
    else
        echo "✗ $1 missing"
        return 1
    fi
}

# Function to test API connectivity
test_api() {
    local result
    result=$($2 2>&1)
    if [ $? -eq 0 ]; then
        echo "✓ $1 API connected"
        return 0
    else
        echo "✗ $1 API failed: $result"
        return 1
    fi
}

# Check prerequisites
check_command claude
check_command gemini
check_command git

# Check configuration files
[ -f ".claude/settings.json" ] && echo "✓ Claude settings found" || echo "✗ Claude settings missing"
[ -f "CLAUDE.md" ] && echo "✓ Claude config found" || echo "✗ Claude config missing"  
[ -f "GEMINI.md" ] && echo "✓ Gemini config found" || echo "✗ Gemini config missing"

# Test API connectivity
test_api "Claude" "claude 'ping'"
test_api "Gemini" "echo 'ping' | gemini"

echo "=== Health Check Complete ==="
```

### Continuous Monitoring
```bash
# Monitor API usage
cat > monitor-usage.sh << 'EOF'
#!/bin/bash
while true; do
    echo "$(date): Claude usage: $(claude usage --today)"
    echo "$(date): Gemini usage: $(gemini usage 2>/dev/null || echo 'N/A')"
    sleep 3600  # Check every hour
done
EOF

# Run in background
nohup bash monitor-usage.sh > usage.log &
```

## Getting Help

### Community Resources
- **Claude Code Documentation**: https://docs.anthropic.com/en/docs/claude-code
- **GitHub Issues**: Report bugs and feature requests
- **Stack Overflow**: Tag questions with `claude-code` and `gemini-ai`

### Support Channels
```bash
# Check official documentation
claude help
gemini --help

# Submit bug reports with debug info
claude bug-report --include-logs
```

### Self-Help Checklist
Before seeking help, verify:
- [ ] Latest versions installed
- [ ] Configuration files valid JSON/Markdown
- [ ] API keys properly configured
- [ ] Network connectivity working
- [ ] Permissions properly set
- [ ] Debug logs reviewed

---

**Remember**: Most issues are configuration-related. Start with the basics: authentication, permissions, and file locations.