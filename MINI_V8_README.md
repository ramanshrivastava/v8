# 🚀 Mini-V8: Build a JavaScript Engine from Scratch

## A Historically-Grounded, Reasoning-Based Learning Project

---

## 📖 What Is This Project?

**Mini-V8** is a learning-focused implementation of a JavaScript engine based on V8's architecture. This is NOT a production engine - it's a carefully designed educational tool to deeply understand:

- How JavaScript engines work internally
- Compiler design and optimization
- Virtual machine implementation
- Just-In-Time (JIT) compilation
- Garbage collection
- Runtime systems

### Philosophy

Every line of code teaches something. Every decision is documented. Every commit is a complete learning unit.

We don't just code - we **understand why V8 works the way it does**.

---

## 🎯 Learning Outcomes

After completing this project, you will:

### Technical Understanding
✅ **Understand JavaScript execution** from source to machine code
✅ **Implement lexical analysis** and parsing
✅ **Build a bytecode interpreter** from scratch
✅ **Create a JIT compiler** (simplified but real)
✅ **Design an object system** with hidden classes
✅ **Implement garbage collection** (generational GC)
✅ **Optimize performance** using type feedback and inline caches

### Engineering Skills
✅ **Compiler architecture**: Multi-pass compilation, IR design
✅ **Runtime systems**: Virtual machines, execution models
✅ **Performance engineering**: Profiling, optimization, benchmarking
✅ **Systems programming**: Memory management, low-level optimizations
✅ **Software evolution**: See how V8 evolved from 2008-2025

### Conceptual Insights
✅ **Why JavaScript is fast** (hidden classes, ICs, JIT)
✅ **How modern engines work** (tiered compilation, speculation)
✅ **Trade-offs in language implementation** (memory vs speed, compile time vs runtime)

---

## 📊 Project Stats

| Metric | Real V8 | Mini-V8 | Ratio |
|--------|---------|---------|-------|
| **Total Lines** | ~1,500,000 | ~10,000 | 150:1 |
| **Core Engine** | ~400,000 | ~10,000 | 40:1 |
| **Bytecode Opcodes** | ~200 | ~30 | 7:1 |
| **Object Types** | 100+ | 5 | 20:1 |
| **Compilation Tiers** | 4 (Ignition → Sparkplug → Maglev → TurboFan) | 3 (Interpreter → Baseline → Optimizing) | Close! |
| **Time to Build** | 200+ person-years | 200 hours | Efficient learning! |

**Key Insight**: We keep V8's architecture but simplify ruthlessly for learning.

---

## 🗺️ Project Structure

```
mini-v8/                          # Main project directory
│
├── docs/                         # 📚 Documentation & Learning Resources
│   ├── LEARNING_GUIDE.md         # ← Start here!
│   ├── HISTORICAL_TIMELINE.md    # V8's evolution (2008-2025)
│   ├── ADR_TEMPLATE.md           # Template for decisions
│   │
│   ├── adrs/                     # Architecture Decision Records
│   │   ├── 001-scanner-design.md
│   │   ├── 002-ast-representation.md
│   │   ├── 003-bytecode-format.md
│   │   └── ...
│   │
│   ├── comparisons/              # Mini-V8 vs Real V8
│   │   ├── scanner-comparison.md
│   │   ├── parser-comparison.md
│   │   └── ...
│   │
│   ├── checkpoints/              # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   └── ...
│   │
│   ├── diagrams/                 # Visual architecture
│   │   ├── execution-pipeline.svg
│   │   ├── object-model.svg
│   │   └── ...
│   │
│   └── references/               # External resources
│       ├── v8-blog-posts.md
│       ├── papers.md
│       └── key-commits.md
│
├── src/                          # 💻 Source Code
│   ├── scanner/                  # Phase 1: Tokenizer
│   ├── parser/                   # Phase 2: Parser & AST
│   ├── interpreter/              # Phase 3: Bytecode & Interpreter
│   ├── baseline/                 # Phase 4: Baseline JIT
│   ├── objects/                  # Phase 5: Object System
│   ├── runtime/                  # Phase 6: Runtime & IC
│   ├── heap/                     # Phase 7: GC
│   └── compiler/                 # Phase 8: Optimizing Compiler
│
├── tests/                        # 🧪 Tests
│   ├── unit/                     # Unit tests per component
│   ├── integration/              # End-to-end JavaScript tests
│   ├── benchmarks/               # Performance tests
│   └── exercises/                # Learning exercises with solutions
│
├── examples/                     # 📝 JavaScript Code to Run
│   ├── 01-variables.js
│   ├── 02-functions.js
│   ├── 03-objects.js
│   └── ...
│
├── tools/                        # 🛠️ Development Tools
│   ├── visualizer/               # Bytecode visualizer
│   │   └── show_bytecode.py
│   ├── debugger/                 # Interactive debugger
│   │   └── step_debug.py
│   └── profiler/                 # Performance profiler
│       └── compare_perf.py
│
├── include/                      # Public header files
├── third_party/                  # External dependencies (minimal)
├── BUILD.gn                      # Build configuration
├── Makefile                      # Build shortcuts
└── README.md                     # This file
```

---

## 🚀 Getting Started

### Prerequisites

```bash
# Compiler (C++17 required)
g++ --version  # or clang++ --version

# Build tools
make --version

# Python (for tools)
python3 --version

# Optional: GDB for debugging
gdb --version
```

### Quick Start (5 minutes)

```bash
# 1. Clone or navigate to the repo
cd /home/user/v8

# 2. Read the learning guide
cat MINI_V8_LEARNING_GUIDE.md

# 3. Understand the historical context
cat HISTORICAL_TIMELINE.md

# 4. Start Phase 1
# (We'll create this in the next step)
```

### Build Instructions

```bash
# Full build
make

# Build specific phase
make phase1  # Scanner
make phase2  # Parser
make phase3  # Interpreter

# Run tests
make test

# Run benchmarks
make benchmark

# Clean build
make clean
```

### First Program

After Phase 3 (Interpreter) is complete:

```javascript
// examples/hello.js
function greet(name) {
  return "Hello, " + name;
}

print(greet("World"));
```

Run it:
```bash
./mini-v8 examples/hello.js
# Output: Hello, World
```

---

## 📚 Learning Path

### Recommended Study Order

#### Week 1-2: Foundations
1. **Read**: `MINI_V8_LEARNING_GUIDE.md` (this gives you the roadmap)
2. **Read**: `HISTORICAL_TIMELINE.md` (understand V8's evolution)
3. **Study**: Real V8 scanner (`/home/user/v8/src/parsing/scanner.h`)
4. **Implement**: Phase 1 (Scanner)
5. **Complete**: Checkpoint 1

#### Week 3-4: Parsing
1. **Study**: V8 parser (`/home/user/v8/src/parsing/parser.h`)
2. **Read**: ADR-006 through ADR-011
3. **Implement**: Phase 2 (Parser & AST)
4. **Complete**: Checkpoint 2

#### Week 5-7: Bytecode & Execution
1. **Read**: [Ignition Design Doc](https://docs.google.com/document/d/11T2CRex9hXxoJwbYqVQ32yIPMh0uouUZLdyrtmMoL44)
2. **Study**: V8 bytecodes (`/home/user/v8/src/interpreter/bytecodes.h`)
3. **Implement**: Phase 3 (Bytecode Generator & Interpreter)
4. **Complete**: Checkpoint 3
5. **Milestone**: Can run JavaScript programs!

#### Week 8-9: JIT Compilation
1. **Read**: [Sparkplug Blog Post](https://v8.dev/blog/sparkplug)
2. **Study**: V8 baseline (`/home/user/v8/src/baseline/`)
3. **Implement**: Phase 4 (Baseline JIT)
4. **Complete**: Checkpoint 4

#### Week 10-11: Object Model
1. **Read**: [Hidden Classes Design](https://docs.google.com/document/d/1hOaE7vbwdLLXWj3C8hTnnkpE0qSa2P--dtDvwXXEeD0)
2. **Study**: V8 objects (`/home/user/v8/src/objects/map.h`)
3. **Implement**: Phase 5 (Object System)
4. **Complete**: Checkpoint 5

#### Week 12-13: Optimization
1. **Study**: V8 inline caches (`/home/user/v8/src/ic/ic.h`)
2. **Implement**: Phase 6 (Runtime & IC)
3. **Complete**: Checkpoint 6

#### Week 14-15: Memory Management
1. **Read**: [Orinoco GC](https://v8.dev/blog/concurrent-marking)
2. **Study**: V8 heap (`/home/user/v8/src/heap/heap.h`)
3. **Implement**: Phase 7 (Garbage Collection)
4. **Complete**: Checkpoint 7

#### Week 16+: Advanced Optimization
1. **Read**: [TurboFan Design](https://docs.google.com/presentation/d/1H1lLsbclvzyOF3IUR05ZUaZcqDxo7_-8f4yJoxdMooU)
2. **Study**: V8 compiler (`/home/user/v8/src/compiler/`)
3. **Implement**: Phase 8 (Optimizing Compiler)
4. **Complete**: Final Project!

---

## 🎓 Key Features of This Project

### 1. Architecture Decision Records (ADRs)

Every major decision is documented:

```markdown
ADR-001: Scanner Design
- Why we chose this tokenization approach
- Comparison with V8's scanner
- Trade-offs made
- Learning outcomes
```

**Location**: `docs/adrs/`

### 2. Historical Context

Each commit maps to V8's evolution:

```
Commit 1.1 (Scanner basics) ↔ V8 0.1 (2008)
Commit 3.1 (Bytecode design) ↔ V8 5.9 (2017 - Ignition)
Commit 4.1 (Baseline JIT)   ↔ V8 9.1 (2021 - Sparkplug)
```

**Location**: `HISTORICAL_TIMELINE.md`

### 3. Learning Checkpoints

After each phase, test your understanding:

- **Conceptual Quiz**: Questions about design decisions
- **Hands-on Exercises**: Extend the implementation
- **Debugging Challenges**: Find and fix bugs
- **Performance Analysis**: Compare with V8

**Location**: `docs/checkpoints/`

### 4. Comparative Analysis

Side-by-side comparison:

| Feature | Mini-V8 | Real V8 | Why Different? |
|---------|---------|---------|----------------|
| Lines | 200 | 2,000 | Learning simplification |
| Unicode | ASCII only | Full Unicode | Complexity reduction |

**Location**: `docs/comparisons/`

### 5. Interactive Tools

Visualize execution:

```bash
# See bytecode for a JavaScript function
./tools/visualizer/show_bytecode.py examples/function.js

# Step through execution
./tools/debugger/step_debug.py examples/loop.js

# Compare performance
./tools/profiler/compare_perf.py examples/benchmark.js
```

**Location**: `tools/`

---

## 📝 Commit Strategy

### Atomic Commits

Each commit is a complete learning unit:

```
[Phase 1.1] Basic tokenizer - V8 0.1 Scanner

Implements basic tokenization for identifiers and numbers.

V8 Reference: src/parsing/scanner.h:100-200
Historical: Mirrors V8 0.1 (Sept 2008) initial scanner

Design Decisions:
- Chose simple character-by-character approach
- State machine for token recognition

Trade-offs:
- ✅ Easy to understand
- ❌ Not optimized for performance

See docs/adrs/ADR-001.md for full decision record.
```

### Commit Message Format

```
[Phase X.Y] Title - Historical Context

Description

V8 Reference: src/component/file.cc:lines
Related: V8 blog post URL
Historical: Mirrors V8 [version] approach

Design Decisions:
- Decision 1
- Decision 2

Trade-offs:
- ✅ Benefits
- ❌ Limitations

See docs/adrs/ADR-XXX.md
See docs/checkpoints/phaseX-checkpoint.md
```

---

## 🧪 Testing

### Test Organization

```bash
tests/
├── unit/              # Component tests
│   ├── scanner_test.cc
│   ├── parser_test.cc
│   └── ...
│
├── integration/       # JavaScript end-to-end tests
│   ├── basic/
│   ├── functions/
│   ├── objects/
│   └── ...
│
├── benchmarks/        # Performance tests
│   ├── arithmetic.js
│   ├── function_calls.js
│   └── ...
│
└── exercises/         # Learning exercises
    ├── phase1/
    ├── phase2/
    └── ...
```

### Running Tests

```bash
# All tests
make test

# Specific component
make test-scanner
make test-parser

# Integration tests
make test-integration

# Benchmarks
make benchmark

# With verbose output
make test VERBOSE=1
```

### Writing Tests

Example unit test:

```cpp
// tests/unit/scanner_test.cc
#include "gtest/gtest.h"
#include "src/scanner/scanner.h"

TEST(ScannerTest, TokenizeInteger) {
  Scanner scanner("42");
  Token token = scanner.Next();

  EXPECT_EQ(token.type, TokenType::NUMBER);
  EXPECT_EQ(token.value, "42");
}
```

Example integration test:

```javascript
// tests/integration/basic/arithmetic.js
// EXPECT: 8
print(5 + 3);
```

---

## 🛠️ Development Tools

### 1. Bytecode Visualizer

Shows AST and bytecode side-by-side:

```bash
./tools/visualizer/show_bytecode.py examples/function.js
```

Output:
```
JavaScript:
  function add(a, b) { return a + b; }

AST:
  FunctionDeclaration
    ├─ name: "add"
    ├─ params: [a, b]
    └─ body: ReturnStatement
        └─ BinaryExpression (ADD)

Bytecode:
  0000  Ldar a1
  0002  Add a0, [0]
  0005  Return
```

### 2. Interactive Debugger

Step through execution:

```bash
./tools/debugger/step_debug.py examples/loop.js
```

Features:
- Breakpoints on bytecode instructions
- Inspect stack and registers
- View object internals
- Single-step execution

### 3. Performance Profiler

Compare with real V8:

```bash
./tools/profiler/compare_perf.py examples/fibonacci.js
```

Output:
```
Benchmark: Fibonacci(20)

Mini-V8 Interpreter:    120ms
Mini-V8 Baseline JIT:   45ms
Real V8:                2ms

Bottleneck Analysis:
  1. Bytecode dispatch: 40%
  2. Property access:   30%
  3. Function calls:    20%
```

---

## 📖 Documentation

### For Learners

1. **Start**: `MINI_V8_LEARNING_GUIDE.md` - Complete roadmap
2. **History**: `HISTORICAL_TIMELINE.md` - V8's evolution
3. **Checkpoints**: `docs/checkpoints/` - Test understanding
4. **Exercises**: `tests/exercises/` - Hands-on practice

### For Implementation

1. **ADRs**: `docs/adrs/` - Every design decision
2. **Comparisons**: `docs/comparisons/` - Mini vs Real V8
3. **References**: `docs/references/` - V8 blog posts, papers

### For Each Component

Each `src/*/README.md` contains:
- Overview of the component
- Key concepts
- Implementation guide
- V8 references

---

## 🎯 Performance Expectations

### Realistic Goals

We are NOT trying to match V8's performance. We're learning!

| Benchmark | Mini-V8 | Real V8 | Gap |
|-----------|---------|---------|-----|
| **Tokenization** | 1,000 tokens/sec | 100,000 tokens/sec | 100x |
| **Parsing** | 500 functions/sec | 50,000 functions/sec | 100x |
| **Interpretation** | 10,000 ops/sec | 1,000,000 ops/sec | 100x |
| **Baseline JIT** | 100,000 ops/sec | 5,000,000 ops/sec | 50x |

**Why the gap?**
- ✅ We prioritize **clarity** over performance
- ✅ We use **simple algorithms** (easier to understand)
- ✅ We skip **complex optimizations** (harder to learn)

**What we DO match**:
- ✅ Architecture (same high-level design)
- ✅ Concepts (hidden classes, ICs, tiered compilation)
- ✅ Behavior (runs same JavaScript programs)

---

## 🤝 Contributing & Learning Together

### Solo Learning

1. Fork the repository
2. Follow phases sequentially
3. Complete checkpoints
4. Document your insights

### Group Learning

1. Form study groups (2-4 people)
2. Assign phases to pairs
3. Code review each other's work
4. Present learnings to group

### Asking Questions

When stuck:

1. **Check ADR**: Read the relevant ADR
2. **Read V8 Code**: Look at real V8 implementation
3. **Run Debugger**: Use `./tools/debugger/step_debug.py`
4. **Checkpoint Exercises**: Review exercises for hints

---

## 📚 Essential Resources

### V8 Official Documentation

- [V8 Dev Portal](https://v8.dev/)
- [V8 Blog](https://v8.dev/blog)
- [V8 GitHub](https://github.com/v8/v8)

### Key Blog Posts

1. [Ignition Interpreter](https://v8.dev/blog/ignition-interpreter) (2016)
2. [Launching Ignition and TurboFan](https://v8.dev/blog/launching-ignition-and-turbofan) (2017)
3. [Sparkplug Baseline Compiler](https://v8.dev/blog/sparkplug) (2021)
4. [Maglev Mid-Tier Compiler](https://v8.dev/blog/maglev) (2022)

### Academic Papers

1. **"An Efficient Implementation of SELF"** (Hölzle et al., 1989)
   - Hidden classes (maps)
   - Inline caches

2. **"Adaptive Optimization in the Jalapeño JVM"** (Arnold et al., 2000)
   - Multi-tier compilation

3. **"Fast Conservative Garbage Collection"** (Sachindran et al., 2004)
   - Generational GC

### Books

- **"Crafting Interpreters"** by Robert Nystrom
  - Excellent introduction to language implementation

- **"Engineering a Compiler"** by Cooper & Torczon
  - Deep dive into compiler design

---

## 🎓 Learning Outcomes Checklist

After completing Mini-V8, you should be able to:

### Fundamental Understanding
- [ ] Explain how JavaScript source becomes machine code
- [ ] Describe V8's architecture from memory
- [ ] Identify performance bottlenecks in JavaScript code
- [ ] Understand why certain code patterns are fast/slow

### Technical Skills
- [ ] Implement a tokenizer for any language
- [ ] Build a recursive descent parser
- [ ] Design bytecode instruction sets
- [ ] Write a stack-based virtual machine
- [ ] Implement basic JIT compilation
- [ ] Design an object model with hidden classes
- [ ] Implement inline caches
- [ ] Build a garbage collector

### Engineering Insights
- [ ] Navigate V8 codebase confidently
- [ ] Read compiler code in other projects
- [ ] Understand trade-offs in language implementation
- [ ] Design performant APIs (with V8 in mind)

---

## 🚀 Next Steps

### Ready to Start?

1. **Read**: `MINI_V8_LEARNING_GUIDE.md` (30 minutes)
2. **Read**: `HISTORICAL_TIMELINE.md` (30 minutes)
3. **Read**: `docs/adrs/ADR-001-scanner-design.md` (when ready)
4. **Start**: Phase 1 implementation

### Time Commitment

- **Minimum**: 2 hours/week → 20 weeks
- **Recommended**: 10 hours/week → 4 weeks
- **Intensive**: 40 hours/week → 1 week

### Support

- **Documentation**: `docs/` has everything
- **Exercises**: `tests/exercises/` for practice
- **Tools**: `tools/` for visualization

---

## 🎉 What You'll Build

By the end of this project, you'll have:

✅ A **working JavaScript engine** that can run real programs
✅ **Deep understanding** of V8's architecture
✅ **Hands-on experience** with compilers and VMs
✅ **Portfolio project** demonstrating advanced skills
✅ **Foundation** for contributing to real engines (V8, SpiderMonkey, JavaScriptCore)

---

## 📄 License

This is an educational project. The goal is learning, not production use.

Real V8 is licensed under BSD 3-Clause. See [V8 License](https://github.com/v8/v8/blob/main/LICENSE).

---

## 🙏 Acknowledgments

This project is inspired by:
- **V8 Team** at Google - for building an incredible engine and sharing knowledge
- **Lars Bak** - for creating V8 and pioneering JIT techniques
- **Robert Nystrom** - for "Crafting Interpreters" which inspired the pedagogical approach
- **The entire V8 community** - for blog posts, talks, and open source code

---

## 🚀 Let's Begin!

**First step**: Read `MINI_V8_LEARNING_GUIDE.md`

**Question?** Check `docs/adrs/` for design decisions

**Stuck?** Use `tools/debugger/` to visualize execution

**Remember**: The goal is understanding, not perfection. Every compiler you build makes you a better engineer!

---

**Happy Learning! 🎓**
