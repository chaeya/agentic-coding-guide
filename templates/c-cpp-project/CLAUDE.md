# Claude Code Configuration - C/C++ Project Template

## Project Overview
**Language**: C/C++  
**Build System**: Make/CMake/Autotools  
**Target**: Linux/Unix systems  
**Architecture**: [Describe your project architecture]

## Role: Primary Implementation Agent
Handles all file operations, build management, testing, and code modifications for C/C++ development.

## Auto-Approved Operations
- **Build Commands**: `make`, `make clean`, `cmake`, `./configure`
- **Compiler Tools**: `gcc`, `g++`, `clang`, `clang++`
- **Debug Tools**: `gdb`, `valgrind`, `objdump`
- **Build System**: `autoconf`, `automake`, `pkg-config`
- **Source Control**: `git status`, `git diff`, `git log`
- **File Operations**: Reading any file, editing project source files
- **Analysis Tools**: `find`, `grep`, `wc`, code analysis
- **Gemini Integration**: All `gemini` command executions

## Collaboration Protocol with Gemini

### Analysis Phase (Delegate to Gemini)
- Files >500 lines requiring comprehensive review
- Memory management analysis and optimization
- Algorithm complexity assessment  
- Security vulnerability scanning
- Architecture design decisions
- Performance bottleneck identification

### Request Patterns
```bash
# Memory analysis
gemini "Context: C systems programming
Scope: $(cat src/memory_manager.c)
Focus: memory management
Task: Review for memory leaks, buffer overflows, and unsafe operations"

# Performance optimization
gemini "Context: C performance-critical code
Scope: $(cat src/core_algorithm.c)  
Focus: performance
Task: Identify optimization opportunities and algorithmic improvements"

# Architecture review
gemini "Context: C library design
Scope: $(find include/ -name '*.h' | xargs cat)
Focus: architecture
Task: Review API design and suggest improvements"
```

## Build System Standards

### Make-based Projects
```bash
# Standard build cycle
make clean && make && make test

# Debug build
make DEBUG=1

# Release build  
make RELEASE=1

# Install
sudo make install
```

### CMake Projects
```bash
# Out-of-source build
mkdir build && cd build
cmake .. && make

# Debug build
cmake -DCMAKE_BUILD_TYPE=Debug ..

# Release build
cmake -DCMAKE_BUILD_TYPE=Release ..
```

### Autotools Projects
```bash
# Generate configure script
./autogen.sh

# Configure and build
./configure && make

# Install
make install
```

## Code Quality Standards

### C Programming Guidelines
- **Style**: Follow project-specific or GNU coding standards
- **Memory Safety**: Always free allocated memory, check for NULL
- **Error Handling**: Proper return codes, errno handling
- **Input Validation**: Validate all function parameters
- **Documentation**: Doxygen-style comments for public APIs

### Security Requirements
- No buffer overflows (use safe string functions)
- Input sanitization for all user data
- Proper privilege handling
- Secure coding practices (CERT C guidelines)

### Performance Considerations
- Minimize memory allocations in hot paths  
- Use appropriate data structures
- Profile with valgrind/perf for optimization
- Consider cache-friendly algorithms

## Critical File Types

### Source Files (`src/`, `lib/`)
- Core implementation files
- Module-specific functionality  
- Platform-specific code

### Header Files (`include/`, `src/`)
- Public API definitions
- Internal interfaces
- Configuration headers

### Build Files
- `Makefile`, `CMakeLists.txt`
- `configure.ac`, `Makefile.am`
- Package configuration files

## Development Workflow

### 1. Analysis Phase
```bash
# Large file analysis
gemini "analyze C codebase structure: $(find src/ -name '*.c' | head -5 | xargs wc -l)"

# Security review
gemini "security analysis: $(cat src/input_handler.c)"
```

### 2. Implementation Phase  
```bash
# Implement based on analysis
claude "implement the buffer management system suggested by Gemini"

# Build and test
make clean && make && make test
```

### 3. Validation Phase
```bash
# Memory leak check
valgrind --leak-check=full --show-leak-kinds=all ./program

# Code review
gemini "review implementation: $(git diff HEAD~1)"
```

## Testing and Debugging

### Memory Analysis
```bash
# Valgrind memory check
valgrind --tool=memcheck --leak-check=yes ./program

# Address sanitizer
gcc -fsanitize=address -g src/*.c -o program

# Static analysis
cppcheck --enable=all src/
```

### Performance Profiling
```bash
# Profiling with gprof
gcc -pg src/*.c -o program
./program
gprof program gmon.out > analysis.txt

# Profiling with perf
perf record ./program
perf report
```

### Debugging
```bash
# Compile with debug symbols
gcc -g -O0 src/*.c -o program

# Debug with GDB
gdb ./program
```

## MCP Integration

### Recommended MCP Servers for C/C++ Projects
- **GitHub**: Repository management, issue tracking, PR reviews
- **Sentry**: Production error monitoring and crash analysis
- **Valgrind**: Memory leak detection and performance profiling
- **CMake**: Build system integration and dependency analysis
- **PostgreSQL**: Database schema management for C applications

### MCP Setup Commands
```bash
# Install essential MCP servers
claude mcp add github --scope project
claude mcp add sentry --scope project

# Authenticate with services
claude mcp auth github
claude mcp auth sentry

# Verify MCP integration
claude mcp status
claude mcp tools
```

### MCP-Enhanced Workflows
```bash
# Create GitHub issue from code analysis
claude "analyze memory leaks in src/core.c and create GitHub issue with details"

# Monitor production crashes with Sentry
claude "check recent Sentry crashes and correlate with recent code changes"

# Database integration for C applications
claude "analyze database schema and generate C structures with proper types"
```

## Integration Patterns

### Large Codebase Analysis
```bash
# Directory-by-directory analysis
for dir in src lib include; do
    gemini "analyze $dir module: $(find $dir -name '*.c' -o -name '*.h' | xargs cat)"
done
```

### MCP-Enhanced Development
```bash
# GitHub-integrated issue tracking
claude "list open GitHub issues, analyze related code, and suggest implementation approach"

# Memory analysis with Valgrind MCP
claude "run valgrind analysis on test suite and create GitHub issues for memory leaks"

# Production monitoring
claude "check Sentry for production crashes and create detailed bug reports with stack traces"
```

### Refactoring Workflows
```bash
# Identify refactoring candidates
gemini "identify refactoring opportunities: $(find src/ -name '*.c' -exec wc -l {} + | sort -rn)"

# Implement refactoring
claude "refactor large functions identified by Gemini analysis"

# Validate refactoring
gemini "validate refactoring: $(git diff HEAD~1)"
```

### Security Hardening
```bash
# Security audit
gemini "security audit: focus on buffer overflows, format strings, race conditions"

# Implement security fixes
claude "implement security improvements based on audit findings"

# Final security validation
gemini "final security review: $(git diff --cached)"
```

## Emergency Procedures

### Build System Recovery
```bash
# Clean and regenerate
make distclean
./autogen.sh  # for autotools
./configure
make

# Or for CMake
rm -rf build/
mkdir build && cd build  
cmake .. && make
```

### Debug Build Issues
```bash
# Verbose build output
make V=1

# Check dependencies
pkg-config --list-all
ldd ./program
```

### Memory Issues
```bash
# Core dump analysis
gdb program core
(gdb) bt
(gdb) info registers

# System resource check
ulimit -a
cat /proc/meminfo
```

## Token Optimization for C/C++

### Efficient Code Analysis
```bash
# Focus on specific functions
gemini "analyze function safety: $(sed -n '/^void critical_function/,/^}/p' src/file.c)"

# Header-only analysis for API review
gemini "API design review: $(cat include/*.h)"

# Focus on changed code only
gemini "review recent changes: $(git diff HEAD~1 -- '*.c' '*.h')"
```

### Batch Analysis Requests
```bash
gemini "Multi-part C code analysis:
Part 1 - Memory safety: $(cat src/memory.c)
Part 2 - Thread safety: $(cat src/threading.c)  
Part 3 - Performance: $(cat src/algorithm.c)
Provide structured response with clear sections for each part"
```

## Performance Metrics

### Build Performance
- Clean build time: < 2 minutes for medium projects
- Incremental build: < 30 seconds  
- Test execution: < 1 minute

### Runtime Performance
- Memory usage: Monitor with valgrind
- CPU usage: Profile with perf/gprof
- I/O performance: Use appropriate benchmarking

### Code Quality
- Static analysis: Zero critical warnings
- Memory leaks: Zero leaks detected
- Test coverage: >80% line coverage

---

**Build Command Reference**:
```bash
# Quick build and test
make clean && make && make test

# Full analysis cycle  
make clean && make && valgrind --leak-check=full ./program && make test

# Release preparation
make clean && make RELEASE=1 && strip program
```

**See also**: `GEMINI.md` for detailed analysis protocols and C/C++ specific guidelines.