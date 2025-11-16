# 📅 Historical Timeline: V8 Evolution & Mini-V8 Mapping

## How This Document Works

This timeline shows:
1. **Real V8 History**: Major milestones from 2008-2025
2. **Our Mini-V8 Phases**: Which phase corresponds to each V8 era
3. **Key Commits**: Important commits in V8's GitHub history
4. **Design Decisions**: Why V8 evolved the way it did

---

## 🎯 2006-2008: The Birth of V8

### **2006 (Autumn): Project Begins**

**Context**:
- JavaScript was slow (interpreted, not compiled)
- Existing engines: SpiderMonkey (Firefox), JavaScriptCore (Safari)
- Google needed fast JS for Gmail, Google Maps

**Key Decision**: Hire Lars Bak, expert in VM design
- Previously: StrongTalk (Smalltalk VM), HotSpot Java VM
- Goal: Make JavaScript as fast as compiled languages

**Location**: Started in an outbuilding on Lars Bak's farm in Aarhus, Denmark

---

### **September 2, 2008: V8 0.1 - Public Release**

**Announcement**: Released with Google Chrome browser

**Revolutionary Features**:

1. **Hidden Classes (Maps)**
   - **Problem**: JS objects are dictionaries (slow property access)
   - **Solution**: Assign hidden classes to objects with same structure
   - **Impact**: 10x faster property access
   - **V8 Source**: `/home/user/v8/src/objects/map.h`
   - **Our Phase**: Phase 5 (Object System)

2. **Inline Caches (IC)**
   - **Problem**: Property lookups repeated millions of times
   - **Solution**: Cache lookup results by object shape
   - **Impact**: Near-native performance for property access
   - **V8 Source**: `/home/user/v8/src/ic/ic.h`
   - **Our Phase**: Phase 6 (Runtime & IC)

3. **Full-codegen Compiler**
   - **Approach**: AST → Native code directly (no bytecode!)
   - **Why**: Maximize performance, memory was cheap
   - **Trade-off**: High memory usage, slow startup
   - **V8 Source**: (removed in 2017, see git history)
   - **Our Phase**: Phase 4 (Baseline JIT) - similar approach

4. **Generational Garbage Collector**
   - **Approach**: Scavenger (young gen) + Mark-Sweep (old gen)
   - **Innovation**: Concurrent marking, incremental GC
   - **V8 Source**: `/home/user/v8/src/heap/heap.h`
   - **Our Phase**: Phase 7 (GC)

**Performance**:
- **Benchmarks**: 10x faster than contemporary engines
- **SunSpider**: Dominated the benchmark

**Architecture**:
```
JavaScript Source
    ↓
Scanner (Lexer)
    ↓
Parser → AST
    ↓
Full-codegen Compiler
    ↓
Native x86/ARM Code
    ↓
Execute with IC optimization
```

**Key Files** (V8 0.1):
- `src/scanner.cc` - Tokenizer
- `src/parser.cc` - Parser
- `src/full-codegen.cc` - Direct AST→native compiler
- `src/objects.cc` - Object system with Maps
- `src/ic.cc` - Inline caches

**What We Learn**: Phases 1, 2, 5, 6

---

## 🚀 2009-2010: Establishing Dominance

### **2009: Node.js Created**

**Event**: Ryan Dahl creates Node.js, embedding V8

**Impact**:
- V8 powers server-side JavaScript
- Massive ecosystem growth
- Performance becomes even more critical

### **December 2010: Crankshaft Optimizing Compiler**

**Blog Post**: [A New Crankshaft for V8](https://blog.chromium.org/2010/12/new-crankshaft-for-v8.html)

**Motivation**:
- Full-codegen was fast to compile, but not optimized
- Need adaptive optimization based on runtime behavior

**How Crankshaft Works**:

1. **Tier 1**: Run unoptimized code (Full-codegen)
2. **Profiling**: Collect type feedback in runtime
3. **Tier 2**: Optimize hot functions with Crankshaft
4. **Deoptimization**: Fall back if assumptions fail

**Technical Details**:

- **Hydrogen IR**: High-level intermediate representation
  - SSA form (Static Single Assignment)
  - Type-based optimizations

- **Lithium IR**: Low-level, architecture-specific IR
  - Register allocation
  - Code generation

**Optimizations**:
- Type specialization (if we know it's always an integer...)
- Inlining (inline small functions)
- Escape analysis (avoid allocations)
- Common subexpression elimination

**Problems** (we'll discover later):
- ❌ Hydrogen IR complex, hard to maintain
- ❌ Not all JS features optimizable (try-catch, with, etc.)
- ❌ "Optimization cliffs" - subtle code changes = 10x slower

**V8 Source**: (removed in 2017, see git history)

**Our Equivalent**: Phase 8 (Optimizing Compiler)

**Performance Gain**: 2-5x faster on compute-heavy code

---

## 🔄 2011-2015: Incremental Improvements

### **2011: Incremental Marking**

**Problem**: Full GC pauses freeze browser (bad UX)

**Solution**: Spread marking phase across multiple small pauses

**V8 Source**: `/home/user/v8/src/heap/incremental-marking.h`

**Our Phase**: Phase 7 (GC) - simplified version

### **2012-2014: More Optimizations**

- **Concurrent Sweeping** (2012): GC cleanup in background thread
- **Parallel Recompilation** (2013): Compile in background
- **Object.observe** (2014): Native observation (later removed)

---

## 💥 2015: The TurboFan Revolution

### **September 2015: TurboFan Compiler Announced**

**Blog Post**: [Ignition and TurboFan](https://v8.dev/blog/ignition-interpreter)

**Why Replace Crankshaft?**

| Problem with Crankshaft | TurboFan Solution |
|------------------------|-------------------|
| Complex Hydrogen IR | Sea-of-nodes IR (simpler) |
| Can't optimize all JS features | Supports everything |
| Hard to add new optimizations | Modular design |
| Architecture-specific code | Portable IR |

**TurboFan Architecture**:

```
Bytecode (from Ignition)
    ↓
Graph Builder → Sea-of-nodes IR
    ↓
Optimization Passes:
  - Escape Analysis
  - Load/Store Elimination
  - Type Narrowing
  - Inlining
  - Branch Elimination
    ↓
Instruction Selection
    ↓
Register Allocation
    ↓
Code Generation
    ↓
Optimized Native Code
```

**Key Innovation: Sea-of-Nodes IR**
- Nodes represent operations
- Edges represent data flow and control flow
- Easier to optimize than sequential IR

**V8 Source**: `/home/user/v8/src/compiler/`

**Our Phase**: Phase 8 (Simplified TurboFan)

---

## 🎯 2016-2017: The Ignition Era

### **April 2016: Ignition Interpreter Development**

**Motivation**:

**Problem 1: Memory**
- Mobile devices have limited memory
- Full-codegen generates lots of native code
- Average webpage: 50+ MB of compiled code!

**Problem 2: Startup**
- Compiling everything to native is slow
- Users want instant page loads

**Problem 3: Complexity**
- Two compilation pipelines (Full-codegen + Crankshaft)
- Adding new JS features requires touching both

**Solution: Bytecode Interpreter**

**Design Decisions**:

1. **Register-based (not stack-based)**
   - **Why**: Fewer instructions, easier to optimize
   - **CPython uses**: Stack-based (simpler to implement)
   - **V8 chose**: Register-based (better performance)

2. **Explicit Accumulator Register**
   - **Why**: Most operations use one implicit register
   - **Benefit**: Smaller bytecode (no need to specify accumulator)

3. **~200 Bytecode Instructions**
   - **Design**: One instruction per common operation
   - **Trade-off**: More opcodes, but each is simple

**Bytecode Example**:

JavaScript:
```javascript
function add(a, b) {
  return a + b;
}
```

Ignition Bytecode:
```
[generated bytecode for function: add]
  0x00: Ldar a1         ; Load argument 1 (b) into accumulator
  0x02: Add a0, [0]     ; Add argument 0 (a) to accumulator
  0x05: Return          ; Return accumulator
```

**V8 Source**:
- `/home/user/v8/src/interpreter/interpreter.h`
- `/home/user/v8/src/interpreter/bytecodes.h`
- `/home/user/v8/src/interpreter/bytecode-generator.h`

**Our Phase**: Phase 3 (Bytecode Generator & Interpreter)

### **April 2017: Ignition Enabled by Default**

**V8 5.9 Release**

**Impact**:
- **Memory**: 5-15% less memory usage
- **Startup**: 5-10% faster startup
- **Simplicity**: One pipeline (Ignition → TurboFan)

**Architecture Shift**:

**OLD**:
```
Source → Parser → AST → Full-codegen → Native Code
                              ↓ (hot code)
                          Crankshaft → Optimized Code
```

**NEW**:
```
Source → Parser → AST → Ignition → Bytecode
                              ↓ (interpret)
                         Execute Bytecode
                              ↓ (hot code)
                          TurboFan → Optimized Code
```

**What Was Removed**:
- ✂️ Full-codegen compiler (deleted)
- ✂️ Crankshaft compiler (deleted)
- ✂️ Thousands of lines of code!

**Key Commit**: [Enable Ignition by default](https://github.com/v8/v8/commit/...)

---

## 🎨 2018-2020: Refinement & Optimization

### **2018: Bytecode Optimizations**

- **Feedback Vector Optimization**: Smarter type feedback storage
- **Bytecode Flushing**: Delete bytecode for cold functions

### **2019: Pointer Compression**

**Blog Post**: [Pointer Compression in V8](https://v8.dev/blog/pointer-compression)

**Problem**: 64-bit pointers waste memory

**Solution**:
- Store 32-bit offsets instead of 64-bit pointers
- Base pointer per heap region
- **Memory Savings**: 20-40% on 64-bit systems!

**V8 Source**: `/home/user/v8/src/common/ptr-compr.h`

### **2020: Top-Level Await**

**JavaScript Feature**: `await` at module top level

**Impact on V8**: Required changes to module loading

---

## ⚡ 2021: Sparkplug - The Baseline JIT

### **March 2021: Sparkplug Introduced**

**V8 9.1 Release**

**Blog Post**: [Sparkplug - A Non-Optimizing JavaScript Compiler](https://v8.dev/blog/sparkplug)

**Motivation**:

**Problem**:
- Ignition interpreter is slow for medium-hot code
- TurboFan is too slow to compile for medium-hot code
- Gap between interpreted and optimized performance

**Solution**: Add a fast, non-optimizing JIT tier

**Three-Tier Architecture**:

```
Tier 1: Ignition Interpreter
  ↓ (warm code - 10-50 executions)
Tier 2: Sparkplug Baseline JIT (NEW!)
  ↓ (hot code - 1000+ executions)
Tier 3: TurboFan Optimizing JIT
```

**Sparkplug Design**:

1. **Input**: Ignition bytecode (not AST!)
2. **Approach**: Direct bytecode → native translation
3. **Optimizations**: NONE! Just translate instructions
4. **Speed**: Compiles 10x faster than TurboFan

**Example**:

Bytecode:
```
Ldar a1      → Load register a1 into accumulator
Add a0, [0]  → Add register a0 to accumulator
```

Sparkplug x64 Assembly:
```asm
movq rax, [rbp + 16]   ; Load a1 into rax (accumulator)
movq rbx, [rbp + 8]    ; Load a0 into rbx
addq rax, rbx          ; Add rbx to rax
```

**Performance**:
- **Compile Time**: ~5-10ms for typical function
- **Speedup**: 1.5-2x vs Ignition interpreter
- **When**: Compiles after ~10 function calls

**V8 Source**: `/home/user/v8/src/baseline/`

**Our Phase**: Phase 4 (Baseline JIT)

---

## 🔮 2022-2025: Modern V8

### **October 2022: Maglev Mid-Tier Compiler**

**V8 11.0 Release**

**Blog Post**: [Maglev - A New Compiler for V8](https://v8.dev/blog/maglev)

**Motivation**:
- Sparkplug gives 1.5-2x speedup
- TurboFan gives 5-10x speedup but slow to compile
- Want 3-4x speedup with fast compilation

**Four-Tier Architecture**:

```
Tier 1: Ignition (Interpreter)
  ↓
Tier 2: Sparkplug (Baseline JIT)
  ↓
Tier 3: Maglev (Mid-Tier Optimizing JIT) ← NEW!
  ↓
Tier 4: TurboFan (Full Optimizing JIT)
```

**Maglev Features**:
- **Graph-based IR**: Like TurboFan, but simpler
- **Simple optimizations**: Inlining, CSE, simple type propagation
- **Fast compilation**: 3-5x faster than TurboFan
- **Good performance**: 80% of TurboFan's speed

**Trade-off**:
- Compiles faster than TurboFan
- Not as optimized as TurboFan
- Perfect for "pretty hot" code

**V8 Source**: `/home/user/v8/src/maglev/`

**Our Phase**: Phase 8 (optional advanced phase)

### **2023-2025: WebAssembly & Modern Features**

- **WasmGC**: Garbage collection for WebAssembly
- **Shared Memory**: Multi-threaded JavaScript
- **Temporal API**: Modern date/time handling

---

## 📊 Performance Evolution

### Benchmark: Octane (V8 Benchmark Suite)

| Year | Engine Version | Score | Key Technology |
|------|---------------|-------|----------------|
| 2008 | V8 0.1 | 1,000 | Full-codegen + IC |
| 2010 | V8 3.0 | 5,000 | Crankshaft |
| 2015 | V8 4.6 | 15,000 | TurboFan |
| 2017 | V8 5.9 | 18,000 | Ignition + TurboFan |
| 2021 | V8 9.1 | 25,000 | Sparkplug |
| 2023 | V8 11.0 | 30,000 | Maglev |

**20x performance improvement over 15 years!**

---

## 🗺️ Mini-V8 Phase Mapping

| Our Phase | V8 Era | Year | Key Technology | V8 Source |
|-----------|--------|------|----------------|-----------|
| **Phase 1** | V8 0.1 | 2008 | Scanner/Tokenizer | `src/parsing/scanner.h` |
| **Phase 2** | V8 0.1 | 2008 | Parser & AST | `src/parsing/parser.h` |
| **Phase 3** | V8 5.9 | 2017 | Ignition Bytecode + Interpreter | `src/interpreter/` |
| **Phase 4** | V8 9.1 | 2021 | Sparkplug Baseline JIT | `src/baseline/` |
| **Phase 5** | V8 0.1 | 2008 | Object System (Maps, Hidden Classes) | `src/objects/map.h` |
| **Phase 6** | V8 0.1 | 2008 | Runtime & Inline Caches | `src/ic/ic.h` |
| **Phase 7** | V8 0.1 | 2008 | Generational GC | `src/heap/heap.h` |
| **Phase 8** | V8 4.6 | 2015 | TurboFan Optimizing Compiler | `src/compiler/` |

---

## 🎓 Key Design Lessons from V8 History

### Lesson 1: Simple First, Optimize Later (2008 → 2017)
- V8 started with Full-codegen (simple, fast to write)
- Added Crankshaft when performance needed (2010)
- Completely rewrote with Ignition+TurboFan when simplicity mattered (2017)

**Our Approach**: Build interpreter first, add JIT later

### Lesson 2: Tiered Compilation Wins (2021+)
- Multiple tiers balance startup vs peak performance
- Quick compilation for warm code (Sparkplug)
- Slow, heavy optimization for hot code (TurboFan)

**Our Approach**: Phases 3 → 4 → 8 mirror this

### Lesson 3: Bytecode Is King (2017)
- Memory matters (mobile devices)
- Bytecode is compact, portable, analyzable
- Can interpret OR compile from same representation

**Our Approach**: Phase 3 is foundation for everything

### Lesson 4: Hidden Classes Are Essential (2008 → today)
- JavaScript objects are dynamic, but real-world patterns are static
- Hidden classes + inline caches = near-native performance
- Never removed, only optimized

**Our Approach**: Phase 5 & 6 focus on this core insight

### Lesson 5: Measure, Don't Guess (continuous)
- V8 team profiles everything
- Decisions based on real-world websites, not benchmarks
- Performance regression tests on every commit

**Our Approach**: Phase-by-phase benchmarking

---

## 📚 Essential Reading

### V8 Blog Posts (Chronological)

1. [Introducing V8](https://blog.chromium.org/2008/09/new-javascript-engine-for-google-chrome.html) (2008)
2. [A New Crankshaft for V8](https://blog.chromium.org/2010/12/new-crankshaft-for-v8.html) (2010)
3. [Ignition and TurboFan](https://v8.dev/blog/ignition-interpreter) (2016)
4. [Launching Ignition and TurboFan](https://v8.dev/blog/launching-ignition-and-turbofan) (2017)
5. [Pointer Compression](https://v8.dev/blog/pointer-compression) (2019)
6. [Sparkplug](https://v8.dev/blog/sparkplug) (2021)
7. [Maglev](https://v8.dev/blog/maglev) (2022)

### Academic Papers

1. **"An Efficient Implementation of SELF"** (1989) - Hölzle, Chambers, Ungar
   - Origin of hidden classes (maps)
   - Polymorphic inline caches
   - Influenced V8's design

2. **"Adaptive Optimization in the Jalapeño JVM"** (2000)
   - Multi-tier compilation
   - Sampling-based profiling

3. **"Fast Conservative Garbage Collection"** (2004)
   - Generational GC techniques

### V8 Design Documents

- [V8 Design Elements](https://docs.google.com/document/d/1hOaE7vbwdLLXWj3C8hTnnkpE0qSa2P--dtDvwXXEeD0)
- [Ignition Design Doc](https://docs.google.com/document/d/11T2CRex9hXxoJwbYqVQ32yIPMh0uouUZLdyrtmMoL44)
- [TurboFan Design](https://docs.google.com/presentation/d/1H1lLsbclvzyOF3IUR05ZUaZcqDxo7_-8f4yJoxdMooU)

---

## 🎯 How to Use This Timeline

### When Starting Each Phase

1. **Read the corresponding historical section**
   - Understand WHY V8 made this design choice
   - What problem were they solving?

2. **Read the V8 blog post** (if available)
   - See how V8 team explained it

3. **Look at V8 source code** (linked in each section)
   - Compare with what we're building

### During Implementation

- Reference this timeline when making design decisions
- Ask: "How did V8 solve this problem?"
- Understand the evolution: simple → complex → simplified

### After Each Phase

- Reflect: "Why did V8 evolve this component?"
- Compare: "What did we simplify? What did we keep?"

---

## 📈 Next: Begin Phase 1

Now that you understand V8's 17-year evolution, let's start building!

**Phase 1 (Scanner)** mirrors **V8 0.1 (2008)** - where it all began.

See `docs/adrs/ADR-001-scanner-design.md` for our first architectural decision.
