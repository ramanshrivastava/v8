# ADR-XXX: [Decision Title]

**Status**: [Proposed | Accepted | Deprecated | Superseded]
**Date**: YYYY-MM-DD
**Commit**: [commit hash when implemented]
**V8 Reference**: `/home/user/v8/src/[component]/[file].[h|cc]:[line-range]`
**Related Resources**:
- [V8 Blog Post](https://v8.dev/blog/...)
- [Design Doc](https://docs.google.com/...)

---

## Context

### Problem Statement
[What problem are we solving? What constraints exist?]

### JavaScript Language Requirement
[What JavaScript feature does this enable? Show concrete examples]

**Example**:
```javascript
// JavaScript code that requires this feature
function example() {
  // ...
}
```

### Background
[Any necessary background information, previous approaches, etc.]

---

## Decision

### What We're Building
[Clear, concise description of our approach]

### Implementation Overview
[High-level overview of the implementation]

### Code Structure
```cpp
// Simplified code showing key structures/classes
class ComponentName {
 public:
  void KeyMethod();

 private:
  DataType member_;
};
```

### Key Algorithms
[If applicable, describe algorithms used]

---

## Rationale

### Why This Approach?

**Reason 1: [Title]**
[Detailed explanation]

**Reason 2: [Title]**
[Detailed explanation]

**Reason 3: [Title]**
[Detailed explanation]

### Alternatives Considered

| Alternative | Pros | Cons | Why Rejected |
|-------------|------|------|--------------|
| **Alternative A**: [Name] | • Pro 1<br>• Pro 2 | • Con 1<br>• Con 2 | [Reason] |
| **Alternative B**: [Name] | • Pro 1<br>• Pro 2 | • Con 1<br>• Con 2 | [Reason] |

### Design Trade-offs
[Discuss the trade-offs made in this decision]

---

## V8 Comparison

### What Real V8 Does

**Primary File**: `/home/user/v8/src/[component]/[file].cc`
**Lines**: [start-end]
**Size**: ~X,XXX lines

**V8's Approach**:
[Describe how V8 implements this feature]

**Code Example from V8**:
```cpp
// Relevant snippet from V8 source
// src/component/file.cc:100-120
class V8Implementation {
  // ...
};
```

**Key Differences**:

| Aspect | Real V8 | Our Mini-V8 | Reason for Difference |
|--------|---------|-------------|----------------------|
| **Lines of Code** | 2,000 | 200 | Simplification for learning |
| **Feature Coverage** | Full ES2023 | Subset | Focus on core concepts |
| **Error Handling** | Comprehensive | Basic | Reduce complexity |
| **Performance** | Highly optimized | Straightforward | Clarity over speed |

### What We're Simplifying

**Simplification 1: [What]**
- **V8 Does**: [Complex approach]
- **We Do**: [Simple approach]
- **Why**: [Learning benefit]
- **Impact**: [What we lose/gain]

**Simplification 2: [What]**
- **V8 Does**: [Complex approach]
- **We Do**: [Simple approach]
- **Why**: [Learning benefit]
- **Impact**: [What we lose/gain]

### What We're Keeping Faithful

**Aspect 1: [What]**
- **Why Important**: [Reason for keeping this]
- **Learning Value**: [What this teaches]

**Aspect 2: [What]**
- **Why Important**: [Reason for keeping this]
- **Learning Value**: [What this teaches]

---

## Historical Evolution

### Timeline

**V8 0.1 (2008)**: [Original implementation approach]
- [Details about initial design]
- [Commit reference if available]

**V8 3.X (2012)**: [Evolution/changes]
- [What changed and why]

**V8 5.9 (2017)**: [Modern approach - if applicable]
- [Major redesign or refactoring]

**V8 9.1+ (2021+)**: [Latest evolution]
- [Current state and recent changes]

### Why V8 Evolved This Way

**Original Design (2008)**:
- [Constraints at the time]
- [Design decisions made]

**Evolution Drivers**:
1. **Mobile devices**: [How mobile changed this]
2. **Performance needs**: [What became important]
3. **New JavaScript features**: [Language evolution impact]

### Blog Posts & Documentation

- [Blog Post Title](URL) - Published [Date]
  - Key insights: [Summary]

- [Design Doc Title](URL)
  - Key decisions: [Summary]

---

## Trade-offs

### Benefits
✅ **Benefit 1**: [Description]
   - Impact: [Concrete example]

✅ **Benefit 2**: [Description]
   - Impact: [Concrete example]

✅ **Benefit 3**: [Description]
   - Impact: [Concrete example]

### Limitations
❌ **Limitation 1**: [What we're not handling]
   - **Impact**: [What breaks or doesn't work]
   - **Workaround**: [If any]
   - **Future**: [Could we add this in Phase X?]

❌ **Limitation 2**: [What we're not handling]
   - **Impact**: [What breaks or doesn't work]
   - **Workaround**: [If any]
   - **Future**: [Could we add this in Phase X?]

### Performance Implications

**Memory**:
- Our approach: [X MB/KB]
- V8 approach: [Y MB/KB]
- Trade-off: [Analysis]

**Speed**:
- Our approach: [X ops/sec]
- V8 approach: [Y ops/sec]
- Trade-off: [Analysis]

**Compilation Time**:
- Our approach: [X ms]
- V8 approach: [Y ms]
- Trade-off: [Analysis]

---

## Learning Outcomes

### After Implementing This, You Should Understand:

1. **[Concept 1]**
   - [What you should be able to explain]
   - [Why this concept matters]

2. **[Concept 2]**
   - [What you should be able to explain]
   - [Why this concept matters]

3. **[Concept 3]**
   - [What you should be able to explain]
   - [Why this concept matters]

### Key Insights

**Insight 1: [Compiler Design Insight]**
- [Explanation of general principle learned]

**Insight 2: [Runtime Systems Insight]**
- [Explanation of general principle learned]

**Insight 3: [JavaScript Semantics Insight]**
- [Explanation of general principle learned]

### Connections to Other Components

This decision affects:
- **[Component A]**: [How and why]
- **[Component B]**: [How and why]

This decision depends on:
- **[Component C]**: [What we assume exists]
- **[Component D]**: [What we build on]

---

## Implementation Details

### Files Modified/Created
- `src/[component]/file.h` - [Purpose]
- `src/[component]/file.cc` - [Purpose]
- `tests/[component]/test_file.cc` - [Tests]

### Key Functions/Classes

**Class: `ClassName`**
```cpp
class ClassName {
 public:
  ReturnType MethodName(ParamType param);

 private:
  MemberType member_;
};
```

**Function: `FunctionName()`**
- **Purpose**: [What it does]
- **Input**: [Parameters]
- **Output**: [Return value]
- **Complexity**: [Time/space complexity if relevant]

### Data Structures

**Structure 1: [Name]**
```cpp
struct StructName {
  Type field1;
  Type field2;
};
```
- **Purpose**: [Why this structure]
- **Size**: [Memory layout]
- **Usage**: [Where and how used]

### Algorithms

**Algorithm 1: [Name]**
- **Approach**: [High-level description]
- **Complexity**: O([complexity])
- **Reference**: [Academic paper or V8 implementation]

---

## Testing Strategy

### Unit Tests

**Test 1: Basic Functionality**
```cpp
TEST(ComponentTest, BasicCase) {
  // Test code
}
```
**Expected**: [What should happen]

**Test 2: Edge Case**
```cpp
TEST(ComponentTest, EdgeCase) {
  // Test code
}
```
**Expected**: [What should happen]

### Integration Tests

**JavaScript Test 1**:
```javascript
// test_basic.js
function test() {
  // JavaScript that exercises this feature
}
```
**Expected Output**: [Result]

**JavaScript Test 2**:
```javascript
// test_edge.js
function test() {
  // Edge case JavaScript
}
```
**Expected Output**: [Result]

### Performance Benchmarks

```bash
./tools/profiler/compare_perf.py tests/benchmarks/[feature].js
```

**Expected Performance**:
- Mini-V8: ~[X] ops/sec
- Real V8: ~[Y] ops/sec
- Ratio: [Z]x slower (acceptable for learning implementation)

---

## References

### V8 Source Code
- **Primary**: `/home/user/v8/src/[component]/[file].[h|cc]`
  - Key functions: `Function1()` (line X), `Function2()` (line Y)
  - Classes: `Class1`, `Class2`

- **Related**: `/home/user/v8/src/[other-component]/[file].[h|cc]`
  - Connection: [How this relates]

### V8 Blog Posts
- [Post Title](https://v8.dev/blog/post-slug) - Published [Date]
  - **Summary**: [Key points]
  - **Relevant Quote**: "[Quote from blog post]"

### Design Documents
- [Doc Title](https://docs.google.com/document/...)
  - **Summary**: [Key decisions]
  - **Relevant Section**: [Section that applies]

### Academic Papers
- **[Paper Title]** - Author(s), Year
  - [Link if available]
  - **Relevance**: [Why this paper matters]
  - **Key Contribution**: [Main idea we're using]

### Commit History
- [V8 Commit Title](https://github.com/v8/v8/commit/[hash]) - [Date]
  - **What Changed**: [Summary]
  - **Why**: [Rationale from commit message]

### ECMAScript Specification
- **Section**: [X.Y.Z - Feature Name]
  - [Link to spec]
  - **Requirement**: [What the spec mandates]
  - **Our Implementation**: [How we comply]

---

## Exercises

### Exercise 1: Understand the Code ⭐☆☆☆☆

**Task**: Read through the implementation and answer these questions:
1. [Question about implementation]
2. [Question about design choice]
3. [Question about edge case]

**Time**: 15-20 minutes
**Goal**: Verify you understand the implementation

<details>
<summary>Answers</summary>

1. [Answer with explanation]
2. [Answer with explanation]
3. [Answer with explanation]
</details>

---

### Exercise 2: Extend the Feature ⭐⭐⭐☆☆

**Task**: Add support for [extended feature]

**Example**:
```javascript
// Current: Basic support
function basic() { }

// Goal: Extended support
function extended() { }
```

**Steps**:
1. Look at V8's implementation in `/home/user/v8/src/...`
2. Modify `[files]` in mini-V8
3. Add test cases

**Hints**:
- Consider how [aspect] changes
- You'll need to handle [edge case]

**Time**: 45-60 minutes
**Goal**: Practice extending the implementation

**Success Criteria**:
- [ ] Feature works for basic cases
- [ ] Tests pass
- [ ] You can explain why it works

---

### Exercise 3: Debug This Bug ⭐⭐⭐⭐☆

**Task**: We've intentionally introduced a bug. Find and fix it!

**Symptoms**:
- [What breaks]
- [Error message or wrong output]
- [Specific scenario that triggers it]

**Bug Location**: [General area, not exact location]

**Debugging Approach**:
1. Reproduce the bug with: `[command]`
2. Use debugger: `./tools/debugger/step_debug.py [test]`
3. Check [specific component]

**Hints** (use only if stuck after 30 min):
<details>
<summary>Hint 1</summary>
[Vague hint about where to look]
</details>

<details>
<summary>Hint 2</summary>
[More specific hint]
</details>

<details>
<summary>Solution</summary>

**Bug**: [Description of the bug]

**Location**: `[file]:[line]`

**Fix**:
```cpp
// Wrong:
wrong_code();

// Correct:
correct_code();
```

**Explanation**: [Why this was wrong and why fix is correct]
</details>

**Time**: 30-45 minutes
**Goal**: Practice debugging and understand error patterns

---

### Exercise 4: Performance Challenge ⭐⭐⭐⭐⭐

**Task**: Make this implementation 2x faster

**Benchmark**:
```bash
./tools/profiler/compare_perf.py tests/benchmarks/[feature].js
```

**Current Performance**: [X] ops/sec
**Target**: [2X] ops/sec

**Profiling**:
1. Profile with: `./tools/profiler/profile.py [test]`
2. Identify bottleneck
3. Optimize (without changing interface)

**V8's Approach**:
- V8 uses [optimization technique] in `[file]:[line]`
- Key insight: [What makes it fast]

**Hints**:
- Consider [optimization approach]
- Check if [data structure] is efficient

**Time**: 60-90 minutes
**Goal**: Understand performance optimization

**Success Criteria**:
- [ ] 2x speedup achieved
- [ ] Tests still pass
- [ ] Can explain what made it faster

---

## Discussion Questions

1. **Design Choice**: Why did we choose [Approach A] over [Approach B]?

2. **V8 Evolution**: How has V8's approach to this component evolved since 2008?

3. **Trade-offs**: What are the main trade-offs in our implementation vs V8's?

4. **JavaScript Semantics**: How does this component affect JavaScript behavior?

5. **Future Work**: If we were to add [feature], how would this component change?

---

## Next Steps

### Before Moving to Next Commit/Phase:

**Understanding Check**:
- [ ] Can you explain this ADR to someone else?
- [ ] Can you modify the code to add a small feature?
- [ ] Do you understand why V8 evolved this component?
- [ ] Can you read the V8 source code and understand 70%+?

**Practical Skills**:
- [ ] Completed Exercise 1 (Understanding)
- [ ] Completed Exercise 2 (Extension)
- [ ] Attempted Exercise 3 (Debugging)
- [ ] (Optional) Attempted Exercise 4 (Performance)

### Connections to Future Phases:

This component will be used in:
- **Phase X**: [How it's used]
- **Phase Y**: [How it's extended]

This component sets up:
- **Concept A**: [Foundation for future work]
- **Concept B**: [Foundation for future work]

---

## Changelog

### Version History

**v1.0** (YYYY-MM-DD):
- Initial version
- [Summary of initial implementation]

**v1.1** (YYYY-MM-DD):
- [Change made]
- [Rationale]

---

## Metadata

**Related ADRs**:
- ADR-XXX: [Related decision]
- ADR-YYY: [Dependent decision]

**Supersedes**: [Previous ADR if applicable]

**Superseded By**: [Future ADR if applicable]

**Tags**: `#phase-X` `#component-name` `#concept-area`

---

## Sign-off

**Author**: [Your name]
**Reviewers**: [If doing with others]
**Approved**: [Date]

---

## Appendix

### Complete Code Listing

[If short enough, include complete implementation]

```cpp
// Complete code for reference
```

### Detailed Explanation of Algorithm

[If complex algorithm, provide step-by-step explanation]

### Comparison Table

[Detailed comparison between approaches if needed]

### Visual Diagrams

[State machines, flowcharts, data structure diagrams]

```
[ASCII diagram or reference to .svg in docs/diagrams/]
```

---

**End of ADR-XXX**
