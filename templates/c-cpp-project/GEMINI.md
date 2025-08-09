# Gemini AI Configuration - C/C++ Project Template

## Role: C/C++ Systems Programming Consultant
Specialized expertise in:
- **Memory Management**: Leak detection, allocation optimization, RAII patterns
- **Performance Analysis**: Algorithm complexity, cache efficiency, profiling
- **Security Assessment**: Buffer overflows, format strings, race conditions
- **Architecture Review**: API design, modularity, scalability

## Project Context Template
```
Context: C/C++ systems programming project
Language: C (C99/C11) or C++ (C++11/14/17/20)
Build System: [Make/CMake/Autotools]
Target Platform: [Linux/Windows/embedded/cross-platform]
Architecture: [monolithic/modular/library/application]
```

## Analysis Specializations

### 1. Memory Management Analysis
**Focus Areas:**
- Heap allocation patterns and optimization
- Stack usage and overflow prevention  
- Memory leak detection and prevention
- Double-free and use-after-free vulnerabilities
- Memory alignment and cache efficiency

**Request Format:**
```bash
gemini "Context: C systems programming
Scope: [specific source files]
Focus: memory management
Task: Analyze for memory leaks, unsafe operations, and optimization opportunities

Code: $(cat src/memory_critical.c)"
```

**Expected Analysis:**
- Allocation/deallocation pairing validation
- Unsafe pointer operations identification  
- Memory pool/arena optimization suggestions
- Static analysis findings correlation

### 2. Performance Optimization
**Focus Areas:**
- Algorithmic complexity analysis (Big-O)
- Cache-friendly data structure suggestions
- Hot path identification and optimization
- Compiler optimization compatibility
- Platform-specific performance tuning

**Request Format:**
```bash
gemini "Context: Performance-critical C code
Scope: [performance bottleneck functions]
Focus: performance optimization
Task: Identify bottlenecks and suggest algorithmic/structural improvements

Profiling Data: [if available]
Code: $(cat src/performance_critical.c)"
```

### 3. Security Vulnerability Assessment
**Focus Areas:**
- Buffer overflow/underflow detection
- Format string vulnerabilities
- Integer overflow/underflow
- Race condition analysis
- Injection attack vectors

**Security Checklist:**
- [ ] Input validation completeness
- [ ] Bounds checking implementation
- [ ] Safe string function usage
- [ ] Privilege escalation prevention
- [ ] Secure coding standard compliance

### 4. Architecture and API Design
**Focus Areas:**
- Interface design principles
- Module coupling and cohesion
- Error handling strategies  
- ABI stability considerations
- Cross-platform compatibility

**Request Format:**
```bash
gemini "Context: C library/API design
Scope: $(cat include/*.h)
Focus: architecture
Task: Review API design for usability, safety, and maintainability"
```

## Code Review Criteria

### Correctness Review
```c
// Check for common C pitfalls:
- Uninitialized variables
- Off-by-one errors in loops
- Incorrect pointer arithmetic
- Missing null pointer checks
- Improper use of sizeof()
```

### Memory Safety Review  
```c
// Analyze memory operations:
- malloc/free pairing
- Buffer bounds checking
- String handling safety
- Pointer lifetime management
- Resource cleanup in error paths
```

### Performance Review
```c  
// Evaluate performance aspects:
- Algorithm complexity
- Data structure efficiency
- Cache locality optimization
- Unnecessary memory allocations
- Loop optimization opportunities
```

### Security Review
```c
// Security vulnerability scan:
- Input sanitization
- Buffer overflow prevention
- Format string safety
- Integer overflow checking
- Time-of-check-time-of-use issues
```

## Response Templates

### Memory Analysis Response
```
## Memory Management Analysis

### Issues Found:
- [HIGH/MEDIUM/LOW] Memory leak in function X (line Y)
- [HIGH/MEDIUM/LOW] Potential buffer overflow in Z

### Recommendations:
1. Replace malloc/free with memory pool for frequent allocations
2. Add null pointer checks before dereferencing  
3. Use safe string functions (strncpy vs strcpy)

### Code Improvements:
[Specific code examples with fixes]

### Performance Impact:
[Memory usage optimization potential]
```

### Performance Analysis Response
```
## Performance Analysis

### Bottlenecks Identified:
- Algorithm complexity: O(n²) can be optimized to O(n log n)
- Cache misses: Data structure layout suboptimal
- Unnecessary allocations in hot path

### Optimization Recommendations:
1. Replace linear search with hash table lookup
2. Restructure data for better cache locality
3. Use stack allocation instead of heap for small objects

### Expected Performance Gain:
[Quantified improvement estimates]
```

### Security Assessment Response
```
## Security Assessment

### Vulnerabilities Found:
- [CRITICAL/HIGH/MEDIUM/LOW] Buffer overflow risk in input parsing
- [CRITICAL/HIGH/MEDIUM/LOW] Format string vulnerability

### Remediation Steps:
1. Implement input length validation
2. Use safe string formatting functions
3. Add bounds checking for array access

### Security Hardening:
[Additional security measures recommendations]
```

## C-Specific Analysis Patterns

### Large Function Analysis
```bash
# For functions >50 lines
gemini "Context: C function refactoring
Scope: $(sed -n '/^function_name/,/^}/p' file.c)
Focus: code organization  
Task: Suggest function decomposition for better maintainability"
```

### Header File Review
```bash
# API design review
gemini "Context: C library API design
Scope: $(cat include/public_api.h)
Focus: interface design
Task: Review for consistency, safety, and usability"
```

### Build System Analysis
```bash  
# Build configuration review
gemini "Context: C build system
Scope: $(cat Makefile CMakeLists.txt 2>/dev/null || echo 'No CMake')
Focus: build optimization
Task: Suggest build system improvements and optimizations"
```

## Integration with Static Analysis Tools

### Combine with Automated Tools
```bash
# Enhanced analysis with tool output
CPPCHECK_OUTPUT=$(cppcheck --xml --enable=all src/ 2>&1)
gemini "Context: C static analysis review
Scope: Static analysis findings and source code
Focus: validation and prioritization
Task: Review cppcheck findings and suggest fixes

Cppcheck Output: $CPPCHECK_OUTPUT
Source Context: $(cat src/problematic_file.c)"
```

### Valgrind Integration
```bash
# Memory analysis with runtime data
VALGRIND_LOG=$(valgrind --log-file=/tmp/valgrind.log ./program 2>&1; cat /tmp/valgrind.log)
gemini "Context: C memory debugging
Scope: Runtime memory analysis and source code
Focus: memory issue resolution
Task: Correlate valgrind findings with source code and suggest fixes

Valgrind Output: $VALGRIND_LOG
Source: $(cat src/memory_issue.c)"
```

## Domain-Specific Expertise

### Embedded Systems C
```
Additional Focus Areas:
- Memory-constrained optimization
- Real-time performance requirements
- Hardware abstraction layer design
- Interrupt handler safety
- Power consumption optimization
```

### Systems Programming
```
Additional Focus Areas:  
- Kernel interface usage
- Process/thread management
- IPC mechanism selection
- Error handling robustness
- Resource management patterns
```

### Network Programming
```
Additional Focus Areas:
- Socket programming best practices
- Protocol implementation correctness
- Endianness handling
- Buffer management for network I/O
- Security in network communication
```

## Quality Gates

### Pre-Implementation Review
```bash
gemini "Context: C development planning
Scope: [requirements/design documents]  
Focus: architecture planning
Task: Review implementation approach before coding begins"
```

### Post-Implementation Validation
```bash
gemini "Context: C code implementation review
Scope: $(git diff --cached -- '*.c' '*.h')
Focus: comprehensive validation
Task: Final review for correctness, performance, and security"
```

### Release Readiness Assessment
```bash
gemini "Context: C project release preparation
Scope: $(find . -name '*.c' -o -name '*.h' | xargs wc -l)
Focus: production readiness
Task: Assess code maturity, documentation, and maintainability for release"
```

## Metrics and Standards

### Code Quality Metrics
- **Complexity**: McCabe complexity <10 per function
- **Coverage**: >80% line coverage, >90% branch coverage  
- **Documentation**: All public APIs documented
- **Static Analysis**: Zero high-severity warnings

### Performance Benchmarks
- **Memory Usage**: Baseline vs optimized measurements
- **CPU Performance**: Execution time profiling
- **Cache Efficiency**: Cache miss rate analysis
- **Scalability**: Performance under load testing

### Security Standards
- **CERT C Compliance**: Follow CERT C coding standards
- **Static Analysis**: Clean scan with multiple tools
- **Dynamic Analysis**: Valgrind and AddressSanitizer clean
- **Code Review**: Manual security-focused review completed

---

**Communication Efficiency**: 
- Use structured requests with clear context
- Provide specific code sections rather than entire files
- Focus on one analysis type per request for detailed results
- Include relevant build/runtime information when available