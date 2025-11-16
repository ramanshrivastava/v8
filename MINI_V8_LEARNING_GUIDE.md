# 🎓 Mini-V8: Historically-Grounded Learning Project

## Building a JavaScript Engine from Scratch - Based on V8 Architecture

---

## 📋 Project Philosophy

This is NOT just a coding project - it's a **deep learning journey** through JavaScript engine internals, compiler design, and runtime optimization. Each commit teaches fundamental concepts through:

- **Architecture Decision Records (ADRs)**: Why we make each design choice
- **Historical Context**: How V8 evolved from 2008 to today
- **Comparative Analysis**: Mini-V8 vs Real V8 side-by-side
- **Learning Checkpoints**: Quizzes, exercises, and debugging challenges
- **Reasoning-Based**: Understanding the "why" behind every decision

---

## 🎯 What You'll Learn

### Core Concepts
- ✅ Lexical analysis and tokenization
- ✅ Recursive descent parsing for JavaScript
- ✅ Abstract Syntax Tree (AST) construction
- ✅ Bytecode compilation and instruction design
- ✅ Stack-based virtual machine execution
- ✅ Just-In-Time (JIT) compilation fundamentals
- ✅ Type feedback and speculative optimization
- ✅ Hidden classes and inline caches
- ✅ Garbage collection (generational GC)
- ✅ Deoptimization and bailout mechanisms

### Engineering Skills
- ✅ Compiler architecture and multi-tier execution
- ✅ Performance optimization strategies
- ✅ Memory management in systems programming
- ✅ Runtime type systems
- ✅ Incremental development with atomic commits

---

## 📊 Project Structure

```
mini-v8/
├── README.md                    # Project overview
├── LEARNING_GUIDE.md            # This file
├── HISTORICAL_TIMELINE.md       # V8 evolution mapped to our commits
│
├── docs/
│   ├── adrs/                    # Architecture Decision Records
│   │   ├── 001-scanner-design.md
│   │   ├── 002-ast-representation.md
│   │   ├── 003-bytecode-format.md
│   │   ├── 004-hidden-classes.md
│   │   └── ...
│   │
│   ├── comparisons/             # Mini-V8 vs Real V8
│   │   ├── scanner-comparison.md
│   │   ├── parser-comparison.md
│   │   ├── bytecode-comparison.md
│   │   └── ...
│   │
│   ├── diagrams/                # Visual architecture
│   │   ├── execution-pipeline.svg
│   │   ├── object-model.svg
│   │   ├── compilation-tiers.svg
│   │   └── ...
│   │
│   ├── checkpoints/             # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   └── ...
│   │
│   └── references/              # V8 references
│       ├── v8-blog-posts.md
│       ├── design-docs.md
│       ├── key-commits.md
│       └── papers.md
│
├── src/
│   ├── scanner/                 # Phase 1: Tokenizer
│   │   ├── scanner.h
│   │   ├── scanner.cc
│   │   ├── token.h
│   │   └── README.md
│   │
│   ├── parser/                  # Phase 2: Parser & AST
│   │   ├── parser.h
│   │   ├── parser.cc
│   │   ├── ast.h
│   │   ├── ast.cc
│   │   └── README.md
│   │
│   ├── interpreter/             # Phase 3: Bytecode & Interpreter
│   │   ├── bytecode-generator.h
│   │   ├── bytecode-generator.cc
│   │   ├── interpreter.h
│   │   ├── interpreter.cc
│   │   ├── bytecodes.h
│   │   └── README.md
│   │
│   ├── baseline/                # Phase 4: Baseline JIT
│   │   ├── baseline-compiler.h
│   │   ├── baseline-compiler.cc
│   │   └── README.md
│   │
│   ├── objects/                 # Phase 5: Object System
│   │   ├── object.h
│   │   ├── js-object.h
│   │   ├── map.h               # Hidden classes
│   │   ├── string.cc
│   │   ├── array.cc
│   │   └── README.md
│   │
│   ├── runtime/                 # Phase 6: Runtime & IC
│   │   ├── runtime.h
│   │   ├── ic.h                # Inline caches
│   │   ├── ic.cc
│   │   └── README.md
│   │
│   ├── heap/                    # Phase 7: Garbage Collection
│   │   ├── heap.h
│   │   ├── heap.cc
│   │   ├── mark-sweep.cc
│   │   └── README.md
│   │
│   └── compiler/                # Phase 8: Optimizing Compiler
│       ├── turbofan-mini.h
│       ├── turbofan-mini.cc
│       └── README.md
│
├── tests/
│   ├── unit/                    # Unit tests per module
│   ├── integration/             # End-to-end tests
│   ├── benchmarks/              # Performance tests
│   └── exercises/               # Learning exercises
│
├── examples/                    # JavaScript code to run
│   ├── 01-variables.js
│   ├── 02-functions.js
│   ├── 03-objects.js
│   ├── 04-loops.js
│   └── ...
│
└── tools/
    ├── visualizer/              # Bytecode visualizer
    │   └── show_bytecode.py
    ├── debugger/                # Step-through debugger
    │   └── step_debug.py
    └── profiler/                # Performance profiler
        └── compare_perf.py
```

---

## 📅 Phased Implementation Timeline

### **Scope Summary**

| Component | Real V8 | Mini-V8 | Ratio |
|-----------|---------|---------|-------|
| Scanner | ~2,000 lines | ~400 lines | 5:1 |
| Parser | ~8,000 lines | ~1,500 lines | 5:1 |
| Bytecode Gen | ~6,000 lines | ~1,200 lines | 5:1 |
| Interpreter | ~5,000 lines | ~1,000 lines | 5:1 |
| Baseline JIT | ~3,000 lines | ~800 lines | 4:1 |
| Objects | ~15,000 lines | ~2,000 lines | 7:1 |
| Runtime/IC | ~10,000 lines | ~1,500 lines | 7:1 |
| GC | ~12,000 lines | ~1,500 lines | 8:1 |
| **TOTAL** | **~61,000 lines** | **~10,000 lines** | **6:1** |

---

## 🚀 Phase 1: Scanner/Tokenizer (4-5 commits, ~400 lines)

**Historical Context**: V8 0.1 (September 2008) - Lars Bak's initial scanner

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 1.1 | Project setup + basic tokens | ADR-001 | src/parsing/scanner.h:50-150 | 150 | Lexical analysis, token types |
| 1.2 | Keywords & identifiers | ADR-002 | src/parsing/scanner.cc:200-400 | 100 | JavaScript keywords, Unicode handling (simplified) |
| 1.3 | String literals & templates | ADR-003 | src/parsing/scanner.cc:600-800 | 100 | String tokenization, escape sequences |
| 1.4 | Numbers (int, float, hex, binary) | ADR-004 | src/parsing/scanner.cc:900-1100 | 100 | Number parsing, IEEE 754 basics |
| 1.5 | Error recovery & position tracking | ADR-005 | src/parsing/scanner.cc:1200-1400 | 100 | Error handling, source locations |

**Checkpoint 1**: Tokenize a JavaScript file and compare with V8's d8 output

---

## 🌲 Phase 2: Parser & AST (5-6 commits, ~1,500 lines)

**Historical Context**: V8 0.1 (2008) - Recursive descent parser, evolved to preparser (2010)

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 2.1 | AST node definitions | ADR-006 | src/ast/ast.h:100-500 | 250 | AST design, node hierarchy |
| 2.2 | Expression parser (precedence) | ADR-007 | src/parsing/parser.cc:1000-1800 | 400 | Operator precedence, expression grammar |
| 2.3 | Variable declarations (var/let/const) | ADR-008 | src/parsing/parser.cc:2000-2500 | 250 | Scoping rules, TDZ (Temporal Dead Zone) |
| 2.4 | Function declarations & calls | ADR-009 | src/parsing/parser.cc:3000-3800 | 300 | Function syntax, arrow functions |
| 2.5 | Control flow (if/while/for) | ADR-010 | src/parsing/parser.cc:4000-4600 | 200 | Statement parsing, block scope |
| 2.6 | Objects & arrays | ADR-011 | src/parsing/parser.cc:5000-5600 | 200 | Object literals, property syntax |

**Checkpoint 2**: Parse a function and visualize AST with our tool

---

## 📦 Phase 3: Bytecode Generator & Interpreter (5 commits, ~2,200 lines)

**Historical Context**: Ignition interpreter introduced in V8 5.9 (April 2017) - replaced Full-codegen

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 3.1 | Bytecode instruction set (30 opcodes) | ADR-012 | src/interpreter/bytecodes.h | 300 | Instruction design, stack machine |
| 3.2 | Register allocation & code gen for expressions | ADR-013 | src/interpreter/bytecode-generator.cc:500-1200 | 500 | Register-based bytecode, local vars |
| 3.3 | Control flow bytecode (jumps) | ADR-014 | src/interpreter/bytecode-generator.cc:1500-2000 | 300 | Jump patching, basic blocks |
| 3.4 | Function calls & return | ADR-015 | src/interpreter/bytecode-generator.cc:2200-2800 | 300 | Call frames, argument passing |
| 3.5 | Interpreter loop (bytecode execution) | ADR-016 | src/interpreter/interpreter.cc:500-1500 | 800 | Dispatch loop, stack frame management |

**Essential Bytecodes** (30 total):

```
Stack Operations:
  Ldar <reg>           - Load accumulator from register
  Star <reg>           - Store accumulator to register
  Mov <src>, <dst>     - Move between registers

Constants:
  LdaZero              - Load 0
  LdaSmi <imm>         - Load small integer
  LdaConstant <idx>    - Load from constant pool
  LdaUndefined         - Load undefined
  LdaNull              - Load null
  LdaTrue/LdaFalse     - Load booleans

Variables:
  LdaGlobal <name>     - Load global variable
  StaGlobal <name>     - Store global variable

Arithmetic:
  Add <reg>            - Add register to accumulator
  Sub <reg>            - Subtract
  Mul <reg>            - Multiply
  Div <reg>            - Divide
  Inc                  - Increment accumulator

Comparison:
  TestEqual <reg>      - Test equality
  TestLessThan <reg>   - Test less than

Control Flow:
  Jump <offset>        - Unconditional jump
  JumpIfTrue <offset>  - Jump if accumulator is true
  JumpIfFalse <offset> - Jump if accumulator is false

Functions:
  CallRuntime <id>     - Call runtime function
  Call <func>, <args>  - Call JavaScript function
  Return               - Return from function

Objects:
  CreateObjectLiteral  - Create object
  CreateArrayLiteral   - Create array
  LdaNamedProperty     - Load object property
  StaNamedProperty     - Store object property
  LdaKeyedProperty     - Load array element
  StaKeyedProperty     - Store array element
```

**Checkpoint 3**: Disassemble bytecode for a function, execute by hand on paper

---

## ⚡ Phase 4: Baseline JIT Compiler (3 commits, ~800 lines)

**Historical Context**: Sparkplug baseline compiler added in V8 9.1 (March 2021)

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 4.1 | x64 code generation basics | ADR-017 | src/baseline/x64/baseline-compiler-x64-inl.h | 300 | Assembly generation, calling conventions |
| 4.2 | Compile arithmetic & variables | ADR-018 | src/baseline/baseline-compiler.cc:200-600 | 300 | Direct bytecode→native translation |
| 4.3 | Inline caches (property access) | ADR-019 | src/ic/ic.cc:100-500 | 200 | IC basics, monomorphic caching |

**Simplified Approach**:
- Direct bytecode-to-x64 translation (no optimization)
- Simple inline caches for property loads
- No deoptimization yet

**Checkpoint 4**: Compare interpreter vs baseline JIT performance

---

## 🎭 Phase 5: Object System & Hidden Classes (4 commits, ~2,000 lines)

**Historical Context**: Hidden classes (Maps) from V8 0.1 (2008) - key to performance

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 5.1 | Base object & Map (hidden class) | ADR-020 | src/objects/map.h | 400 | Hidden class concept, shape transitions |
| 5.2 | Property storage (in-object, fast) | ADR-021 | src/objects/js-object.h | 400 | Property access strategies |
| 5.3 | Strings (flat, internalization) | ADR-022 | src/objects/string.h | 400 | String representation, interning |
| 5.4 | Arrays & elements kinds | ADR-023 | src/objects/js-array.h | 400 | Packed vs holey arrays, SMI elements |
| 5.5 | Functions as objects | ADR-024 | src/objects/js-function.h | 400 | Function objects, closures (basic) |

**Object Model**:
```cpp
// Simplified V8 object structure
class JSObject {
  Map* map_;              // Hidden class (shape)
  Object* properties_;    // Slow properties (dict)
  Object* elements_;      // Indexed properties
  Object* inline_props[]; // Fast in-object properties
};

class Map {
  DescriptorArray* descriptors_;  // Property metadata
  Map* transitions_;              // Shape transitions
  int instance_size_;
  int inobject_properties_;
};
```

**Checkpoint 5**: Create objects, observe hidden class transitions

---

## 🔧 Phase 6: Runtime & Inline Caches (3 commits, ~1,500 lines)

**Historical Context**: Inline caches from V8 0.1, refined through 2010s

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 6.1 | Runtime functions (20 essential) | ADR-025 | src/runtime/runtime.h | 500 | C++ runtime fallbacks |
| 6.2 | Load IC (property reads) | ADR-026 | src/ic/ic.cc:500-1000 | 500 | Monomorphic → Polymorphic → Megamorphic |
| 6.3 | Store IC (property writes) | ADR-027 | src/ic/ic.cc:1200-1700 | 500 | Map transitions with IC |

**IC States**:
- **Uninitialized**: No type feedback yet
- **Monomorphic**: One map seen (fast path)
- **Polymorphic**: 2-4 maps seen (check each)
- **Megamorphic**: Many maps (dictionary lookup)

**Checkpoint 6**: Observe IC state transitions with debugger

---

## 🗑️ Phase 7: Garbage Collection (3 commits, ~1,500 lines)

**Historical Context**: Generational GC from V8 0.1, incremental marking added 2011

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 7.1 | Heap structure & allocation | ADR-028 | src/heap/heap.h | 400 | Young/old generation, pages |
| 7.2 | Scavenger (young gen GC) | ADR-029 | src/heap/scavenger.cc | 600 | Cheney's algorithm, semi-space |
| 7.3 | Mark-sweep (old gen GC) | ADR-030 | src/heap/mark-sweep.cc | 500 | Tri-color marking, sweeping |

**GC Design**:
```
Heap Layout:
┌─────────────────────┐
│ Young Generation    │ ← Frequent GC (Scavenger)
│  - From space       │
│  - To space         │
├─────────────────────┤
│ Old Generation      │ ← Infrequent GC (Mark-Sweep)
│  - Old space        │
│  - Code space       │
├─────────────────────┤
│ Large Object Space  │
└─────────────────────┘
```

**Checkpoint 7**: Trigger GC, observe object movement

---

## 🚀 Phase 8: Optimizing Compiler (Simplified TurboFan) (4 commits, ~2,000 lines)

**Historical Context**: Crankshaft (2010), TurboFan (2015), Maglev (2022)

### Commits

| # | Feature | ADR | V8 Reference | Lines | Learning Focus |
|---|---------|-----|--------------|-------|----------------|
| 8.1 | Type feedback collection | ADR-031 | src/compiler/feedback-vector.h | 400 | Profiling, speculation |
| 8.2 | Simple IR (Intermediate Representation) | ADR-032 | src/compiler/node.h | 500 | Graph-based IR |
| 8.3 | Basic optimizations (inlining, CSE) | ADR-033 | src/compiler/typer.cc | 600 | Type propagation, inlining |
| 8.4 | Deoptimization support | ADR-034 | src/deoptimizer/deoptimizer.cc | 500 | Bailout mechanism |

**Simplified Optimizations**:
- Function inlining (small functions)
- Constant folding
- Dead code elimination
- Speculative type assumptions

**Checkpoint 8**: Run benchmarks, see optimization in action

---

## 📝 Architecture Decision Record (ADR) Template

```markdown
# ADR-XXX: [Decision Title]

**Status**: Accepted
**Date**: 2025-XX-XX
**Commit**: [hash]
**V8 Reference**: `/home/user/v8/src/[file]:[lines]`
**Related Resources**: [V8 blog posts, design docs]

---

## Context

### Problem Statement
What problem are we solving? What are the constraints?

### JavaScript Language Requirement
What JavaScript feature does this enable?

Example:
\`\`\`javascript
// JavaScript code that requires this feature
\`\`\`

---

## Decision

### What We're Building
[Clear description of the approach]

### Code Structure
\`\`\`cpp
// Our mini-V8 implementation
class Scanner {
  // ...
};
\`\`\`

---

## Rationale

### Why This Approach?

1. **Reason 1**: [Explanation]
2. **Reason 2**: [Explanation]

### Alternatives Considered

| Alternative | Pros | Cons | Why Rejected |
|-------------|------|------|--------------|
| Alternative A | ... | ... | ... |
| Alternative B | ... | ... | ... |

---

## V8 Comparison

### What Real V8 Does

**File**: `/home/user/v8/src/[component]/[file].cc` (lines X-Y)

\`\`\`cpp
// Real V8 code snippet
\`\`\`

**Key Differences**:
- V8 handles [complex case]
- V8 optimizes for [scenario]
- V8 includes [additional feature]

### What We're Doing Differently

| Aspect | V8 | Mini-V8 | Rationale |
|--------|-----|---------|-----------|
| Lines of code | 2000 | 200 | Simplification for learning |
| Features | Unicode, perf | ASCII, clarity | Focus on concepts |

---

## Historical Evolution

### Timeline
- **V8 0.1 (2008)**: [Original implementation]
- **V8 3.x (2012)**: [Major change]
- **V8 5.9 (2017)**: [Modern approach - Ignition]
- **V8 9.1 (2021)**: [Latest evolution - Sparkplug]

### Design Evolution
How has this component evolved in V8's history?

---

## Trade-offs

### Benefits
✅ **Benefit 1**: [Explanation]
✅ **Benefit 2**: [Explanation]

### Limitations
❌ **Limitation 1**: [What we're not handling]
❌ **Limitation 2**: [Known simplification]

### Performance Implications
- **Memory**: [Impact]
- **Speed**: [Impact]

---

## Learning Outcomes

After implementing this, you should understand:

1. **Concept 1**: [Explanation]
2. **Concept 2**: [Explanation]
3. **Concept 3**: [Explanation]

### Key Insights
- Insight about compiler design
- Insight about runtime systems
- Insight about JavaScript semantics

---

## References

### V8 Source Code
- `/home/user/v8/src/[file]` (lines X-Y)
- Key functions: `FunctionName()` at line X

### Documentation
- [V8 Blog Post](https://v8.dev/blog/...)
- [Design Doc](https://docs.google.com/document/...)

### Academic Papers
- [Paper title](link) - Relevant concept

### Git History
- [Original commit](https://github.com/v8/v8/commit/...) - When feature was added

---

## Exercises

### Exercise 1: Extend the Feature
**Task**: Add support for [extended feature]
**Difficulty**: ⭐⭐☆☆☆
**Time**: 30 minutes
**Learning Goal**: Understand [concept]

**Hints**:
1. Look at V8's implementation in [file:line]
2. You'll need to modify [files]

### Exercise 2: Debug This Bug
**Task**: We've introduced a bug. Find and fix it.
**Difficulty**: ⭐⭐⭐☆☆
**Bug**: [Description of what breaks]

### Exercise 3: Performance Challenge
**Task**: Make this 2x faster
**Difficulty**: ⭐⭐⭐⭐☆
**Hint**: V8 uses [optimization technique]

---

## Testing

### Unit Tests
\`\`\`cpp
TEST(ScannerTest, BasicTokens) {
  // Test case
}
\`\`\`

### Integration Tests
\`\`\`javascript
// JavaScript code to test
\`\`\`

**Expected Output**: [What should happen]

---

## Next Steps

Before moving to the next commit:
- [ ] Can you explain this to someone else?
- [ ] Can you modify the code to add [feature]?
- [ ] Can you identify the performance bottleneck?
- [ ] Can you read the V8 code comfortably?
```

---

## 🎯 Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding

**Question 1**: Why did we choose [design decision]?
<details>
<summary>Answer</summary>

[Expected answer with reference to ADR-XXX]
</details>

**Question 2**: How does V8's approach differ from ours?
<details>
<summary>Answer</summary>

[Comparison with reference to V8 source]
</details>

### Code Comprehension

**Question 3**: What does this code do?
\`\`\`cpp
// Code snippet from our implementation
\`\`\`

<details>
<summary>Answer</summary>

[Detailed explanation]
</details>

---

## Hands-On Exercises

### Exercise 1: Extend the Feature
**Task**: Add support for [new JavaScript feature]
**Difficulty**: ⭐⭐☆☆☆
**Time**: 30-45 minutes
**Learning Goal**: Understand [concept]

**Steps**:
1. Study how V8 does this in `/home/user/v8/src/...`
2. Modify `[files]` in mini-V8
3. Write tests

**Success Criteria**:
- [ ] Feature works for basic cases
- [ ] Tests pass
- [ ] You can explain why it works

---

### Exercise 2: Debug the Code
**Task**: We've introduced a subtle bug in [component]. Find and fix it.
**Difficulty**: ⭐⭐⭐☆☆

**Symptoms**:
- [What breaks]
- [Error message or wrong output]

**Hints**:
- Check [specific area]
- Consider edge case: [scenario]

**Debugging Tools**:
\`\`\`bash
./tools/debugger/step_debug.py examples/buggy.js
\`\`\`

---

### Exercise 3: Performance Optimization
**Task**: Improve performance by 2x
**Difficulty**: ⭐⭐⭐⭐☆

**Baseline**:
\`\`\`bash
./tools/profiler/compare_perf.py examples/benchmark.js
# Current: 1000 ops/sec
# Target: 2000 ops/sec
\`\`\`

**Hints**:
- V8 uses [optimization technique] in `/home/user/v8/src/...`
- Consider [approach]

---

## Comparative Analysis

### Mini-V8 vs Real V8

| Aspect | Mini-V8 | Real V8 | Why Different? |
|--------|---------|---------|----------------|
| Lines of code | 400 | 2,000 | We skip error recovery, unicode complexity |
| Features | Basic JS | Full ES2023 | Learning focus vs production |
| Performance | ~100 ops/sec | ~10,000 ops/sec | No optimizations yet |

### What We Learned by Simplifying
- Simplification 1 taught us: [insight]
- Simplification 2 revealed: [insight]

---

## Performance Benchmark

Run the benchmark:
\`\`\`bash
make benchmark-phase-X
\`\`\`

**Expected Results**:
- Scanner: ~1,000 tokens/sec
- Parser: ~500 functions/sec
- Interpreter: ~10,000 bytecode instructions/sec

**Bottlenecks**:
- Primary: [where is it slow]
- Secondary: [other bottleneck]

**V8's Solution**:
- V8 optimizes this with: [technique]
- See `/home/user/v8/src/[file]:[line]`

---

## Code Reading Exercise

### Read Real V8 Code

**File**: `/home/user/v8/src/[component]/[file].cc`

**Questions to Answer**:
1. How does V8 handle [edge case]?
2. What optimization does V8 apply at line X?
3. Why does V8 use [data structure]?

**Comparison**:
- Our implementation: [approach]
- V8's implementation: [approach]
- Trade-off: [analysis]

---

## Next Steps

### Before Moving to Phase X+1

Ensure you can:
- [ ] Explain [concept] to someone else clearly
- [ ] Modify the code to add [feature] independently
- [ ] Identify the performance bottleneck and explain V8's optimization
- [ ] Read the equivalent V8 code and understand 70%+ of it
- [ ] Complete all exercises above

### Optional Advanced Challenges
- [ ] Implement [advanced feature]
- [ ] Port to another architecture (ARM instead of x64)
- [ ] Add [optimization technique]

---

## Reflection Questions

1. What was the most surprising thing you learned?
2. What was the hardest concept to grasp?
3. How would you explain [key concept] to a peer?
4. What would you do differently if starting over?

---

## Resources for Further Learning

### V8 Blog Posts
- [Relevant blog post 1](https://v8.dev/blog/...)
- [Relevant blog post 2](https://v8.dev/blog/...)

### Academic Papers
- [Paper on relevant topic](link)

### Videos
- [Conference talk on V8 internals](link)
```

---

## 🔧 Tools for Enhanced Learning

### 1. Bytecode Visualizer
```bash
./tools/visualizer/show_bytecode.py examples/function.js
```

**Output**:
```
JavaScript Source:
  function add(a, b) { return a + b; }

AST:
  FunctionDeclaration
    ├─ name: "add"
    ├─ params: [a, b]
    └─ body: ReturnStatement
        └─ BinaryExpression (ADD)
            ├─ left: Identifier(a)
            └─ right: Identifier(b)

Bytecode:
  0000  Ldar a1        ; Load argument 1 (b)
  0002  Add a0, [0]    ; Add argument 0 (a)
  0005  Return         ; Return accumulator

Execution Trace:
  PC=0000  Stack=[]         Acc=undefined
  PC=0002  Stack=[]         Acc=3          (loaded b)
  PC=0005  Stack=[]         Acc=8          (5 + 3)
  Return: 8
```

### 2. Interactive Debugger
```bash
./tools/debugger/step_debug.py examples/loop.js
```

**Features**:
- Step through bytecode execution
- Inspect registers and stack
- View object internals (Maps, properties)
- Breakpoints on specific opcodes

### 3. Performance Profiler
```bash
./tools/profiler/compare_perf.py examples/fib.js
```

**Comparison Output**:
```
Benchmark: Fibonacci(20)

Mini-V8 (Interpreter):  120ms  (83,333 iterations/sec)
Mini-V8 (Baseline JIT): 45ms   (222,222 iterations/sec)
Real V8:                2ms    (5,000,000 iterations/sec)

Hotspots in Mini-V8:
  1. Bytecode dispatch loop:  40% time
  2. Property access:         30% time
  3. Function call overhead:  20% time
```

### 4. Hidden Class Visualizer
```bash
./tools/visualizer/show_maps.py examples/objects.js
```

**Shows**:
- Map (hidden class) transitions
- In-object vs out-of-object properties
- Transition tree

---

## 📚 Historical Timeline: V8 Evolution

```markdown
# V8 Evolution: 2008-2025

## Phase 1: Birth of V8 (2008)

### September 2, 2008: V8 0.1 - Initial Release
**Commit**: Initial V8 commit
**Our Equivalent**: Phase 1-2 (Scanner, Parser)

**Key Innovations**:
- Hidden classes (Maps) for property access optimization
- Inline caches for fast property lookups
- Full-codegen: Direct source-to-native compilation (no bytecode!)

**Design Philosophy**:
> "Make JavaScript fast by treating it like a compiled language"
> - Lars Bak

**What They Built**:
- Scanner (tokenizer)
- Recursive descent parser
- Full-codegen compiler (AST → x64 directly)
- Generational garbage collector
- Hidden classes + inline caches

---

## Phase 2: Crankshaft Era (2010-2015)

### December 2010: Crankshaft Optimizing Compiler
**Our Equivalent**: Phase 8 (Optimizing Compiler)

**Key Innovation**: Type-specializing optimizing compiler

**How It Worked**:
1. Run unoptimized code (Full-codegen)
2. Collect type feedback
3. Optimize hot functions with Crankshaft
4. Deoptimize if assumptions fail

**Problems**:
- Complex, hard to maintain (Hydrogen IR)
- Not all JavaScript features optimizable
- Optimization cliffs (subtle code changes = deoptimization)

---

## Phase 3: Ignition + TurboFan (2016-2020)

### April 2017: Ignition Bytecode Interpreter
**V8 5.9 Release**
**Our Equivalent**: Phase 3 (Bytecode + Interpreter)

**Why The Change?**:
- **Memory**: Bytecode is ~5x smaller than native code
- **Startup**: Faster than compiling to native
- **Simplicity**: Easier to add new JS features

**Architecture Shift**:
```
OLD (Full-codegen + Crankshaft):
  Source → AST → Native Code → Optimized Native

NEW (Ignition + TurboFan):
  Source → AST → Bytecode → Interpret → Optimize
```

**Bytecode Design**:
- Register-based (not stack-based like Python)
- ~200 opcodes
- Accumulator register + explicit registers

### September 2015: TurboFan Compiler
**Replaces Crankshaft**

**Improvements**:
- Sea-of-nodes IR (more flexible than Hydrogen)
- Better optimization (escape analysis, inlining)
- Supports all JavaScript features

---

## Phase 4: Modern V8 (2021-2025)

### March 2021: Sparkplug Baseline JIT
**V8 9.1 Release**
**Our Equivalent**: Phase 4 (Baseline JIT)

**Purpose**: Fast tier between Ignition and TurboFan

**Tiers**:
```
Ignition (Interpreter)
    ↓ (hot function detected)
Sparkplug (Baseline JIT - fast compile, no optimization)
    ↓ (very hot function)
TurboFan (Optimizing JIT - slow compile, heavily optimized)
```

**Sparkplug Design**:
- Direct bytecode → native translation
- No optimization passes
- Compiles in ~1/10th the time of TurboFan

### October 2022: Maglev Mid-Tier Compiler
**V8 11.0 Release**

**Purpose**: Balance between Sparkplug and TurboFan

**Architecture**:
```
Ignition → Sparkplug → Maglev → TurboFan
(interpret) (baseline) (mid-tier) (optimizing)
```

---

## Key Commits to Study

| Date | Feature | Commit | Our Phase |
|------|---------|--------|-----------|
| 2008-09-02 | Initial V8 | [link] | Phase 1-2 |
| 2010-12-06 | Crankshaft | [link] | Phase 8 |
| 2016-09-01 | Ignition interpreter | [link] | Phase 3 |
| 2017-04-18 | Ignition by default | [link] | Phase 3 |
| 2021-03-17 | Sparkplug | [link] | Phase 4 |
| 2022-10-12 | Maglev | [link] | Phase 8 |

---

## Design Decisions Timeline

### Hidden Classes (2008)
**Problem**: JavaScript objects are dictionaries (slow!)
**Solution**: Hidden classes (Maps) track object shape
**Reference**: `/home/user/v8/src/objects/map.h`

### Inline Caches (2008)
**Problem**: Property access requires dictionary lookup
**Solution**: Cache lookup results by object shape
**Reference**: `/home/user/v8/src/ic/ic.h`

### Bytecode (2016)
**Problem**: Native code uses too much memory
**Solution**: Interpret bytecode, compile hot code
**Reference**: `/home/user/v8/src/interpreter/bytecodes.h`

### Tiered Compilation (2021)
**Problem**: TurboFan too slow for medium-hot code
**Solution**: Add fast Sparkplug tier
**Reference**: `/home/user/v8/src/baseline/`
```

---

## 🎓 Commit Message Format

```
[Phase X.Y] Title - Historical Context

Brief description of what this commit implements.

V8 Reference: src/component/file.cc:100-200
Related: V8 blog post on [topic] (https://v8.dev/blog/...)
Historical: Mirrors V8 [version] ([year]) approach to [feature]

Design Decisions:
- Decision 1: We chose [A] over [B] because [reason]
- Decision 2: Simplified [X] by [approach]

Comparison with V8:
- V8 handles [edge case] that we skip for simplicity
- V8 optimizes [scenario] which we'll add in Phase 8

Trade-offs:
- ✅ Simpler code aids understanding
- ❌ Doesn't handle [advanced feature]

Learning Outcomes:
1. Understand [concept 1]
2. See how [compiler technique] works
3. Compare [approach A] vs [approach B]

See docs/adrs/ADR-XXX.md for full decision record.
See docs/checkpoints/phaseX-checkpoint.md for exercises.
```

---

## ✅ What Makes This Approach Superior?

| Feature | Benefit |
|---------|---------|
| **ADRs for Every Decision** | Understand WHY, not just WHAT |
| **Historical Timeline** | See V8's evolution, learn from its journey |
| **Comparative Analysis** | Explicit mini vs real V8, no confusion |
| **Learning Checkpoints** | Active learning through exercises |
| **Reasoning-Based** | Every choice explained and justified |
| **Interactive Tools** | Visualize execution, don't guess |
| **V8 Source References** | Direct links to real code |
| **Atomic Commits** | Each commit is a complete learning unit |
| **Performance Focus** | Understand optimization trade-offs |

---

## 🚀 Getting Started

### Week 1: Project Setup + Phase 1 (Scanner)
- Set up project structure
- Implement basic tokenizer
- Write ADR-001 through ADR-005
- Complete Checkpoint 1

### Week 2-3: Phase 2 (Parser)
- Build AST
- Implement expression parser
- Complete Checkpoint 2

### Week 4-5: Phase 3 (Bytecode + Interpreter)
- Design bytecode format
- Build interpreter
- Complete Checkpoint 3

### Weeks 6-12: Phases 4-8
- Baseline JIT
- Object system
- Inline caches
- GC
- Optimizing compiler

---

## 📖 Ready to Begin?

The first commit will include:
- ✅ Full project structure
- ✅ ADR-001: Scanner Design Decisions
- ✅ Comparison with V8's scanner.cc
- ✅ Historical note: V8 0.1 scanner (2008)
- ✅ Working code (~150 lines)
- ✅ Unit tests
- ✅ README with learning objectives

**Time Investment**: ~200 hours total
**Learning Value**: Understanding one of the most sophisticated pieces of software ever built

Let's build a JavaScript engine from scratch and learn everything about compilers, runtimes, and optimization along the way! 🎯
