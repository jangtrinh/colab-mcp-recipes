# Recipe: Code Explainer

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** Education
> **Tags:** `explanation`, `step-by-step`, `visualization`, `debugging`, `learning`

## 🎯 Goal

Take any piece of complex code and generate a **step-by-step visual explanation** — showing what each line does, variable states at each step, execution flow diagrams, and common pitfalls.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A code snippet or file to explain

## 📝 Prompt Template

```
Using Colab MCP, create a code explanation notebook.

**Code to explain:**
\```
[PASTE YOUR CODE HERE]
\```

**Audience:** [beginner | intermediate | advanced]

1. **Overview**
   - What this code does (1 paragraph, plain English)
   - Input → Output summary
   - Key concepts used (list with brief definitions)

2. **Line-by-Line Breakdown**
   - Split code into logical chunks (3-5 lines each)
   - For each chunk:
     - Show the code with syntax highlighting
     - Explain what it does in plain English
     - Show variable states BEFORE and AFTER execution
     - Highlight any non-obvious behavior

3. **Execution Trace**
   - Run the code with sample input
   - Print intermediate values at each step
   - Show how data transforms through the pipeline

4. **Visual Aids**
   - Flow diagram (ASCII or matplotlib)
   - Data structure visualization (lists, dicts, trees)
   - Memory/reference diagrams if relevant

5. **Common Mistakes**
   - 3 things beginners often get wrong with this pattern
   - How to debug each mistake
   - Alternative approaches

6. **Practice**
   - Modify the code to do [VARIATION]
   - Predict the output before running
```

## 💻 Example Output

### Input Code

```python
# Code to explain
def flatten(nested):
    result = []
    for item in nested:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result

print(flatten([1, [2, 3], [4, [5, 6]], 7]))
```

### Cell 1: Overview

```markdown
## 📖 What This Code Does

This function **flattens a nested list** — it takes a list that contains
other lists (possibly deeply nested) and returns a single flat list with
all the values.

**Input:** `[1, [2, 3], [4, [5, 6]], 7]`
**Output:** `[1, 2, 3, 4, 5, 6, 7]`

### Key Concepts
| Concept | What It Means |
|---------|---------------|
| **Recursion** | A function that calls itself |
| **isinstance()** | Checks if a value is a certain type |
| **extend()** | Adds all items from one list to another |
| **append()** | Adds a single item to a list |
```

### Cell 2: Execution Trace

```python
def flatten_traced(nested, depth=0):
    """Flatten with execution tracing."""
    indent = "  " * depth
    print(f"{indent}→ flatten({nested})")

    result = []
    for item in nested:
        if isinstance(item, list):
            print(f"{indent}  📂 {item} is a list — go deeper!")
            result.extend(flatten_traced(item, depth + 1))
        else:
            print(f"{indent}  📄 {item} is a value — add to result")
            result.append(item)

    print(f"{indent}← returns {result}")
    return result

print("=== Execution Trace ===\n")
output = flatten_traced([1, [2, 3], [4, [5, 6]], 7])
print(f"\n=== Final Result: {output} ===")
```

**Output:**
```
=== Execution Trace ===

→ flatten([1, [2, 3], [4, [5, 6]], 7])
  📄 1 is a value — add to result
  📂 [2, 3] is a list — go deeper!
    → flatten([2, 3])
      📄 2 is a value — add to result
      📄 3 is a value — add to result
    ← returns [2, 3]
  📂 [4, [5, 6]] is a list — go deeper!
    → flatten([4, [5, 6]])
      📄 4 is a value — add to result
      📂 [5, 6] is a list — go deeper!
        → flatten([5, 6])
          📄 5 is a value — add to result
          📄 6 is a value — add to result
        ← returns [5, 6]
    ← returns [4, 5, 6]
  📄 7 is a value — add to result
← returns [1, 2, 3, 4, 5, 6, 7]

=== Final Result: [1, 2, 3, 4, 5, 6, 7] ===
```

### Cell 3: Common Mistakes

```markdown
## ⚠️ Common Mistakes

### 1. Using `append` instead of `extend`
❌ `result.append(flatten(item))` → `[1, [2, 3], 4, [5, 6], 7]`
✅ `result.extend(flatten(item))` → `[1, 2, 3, 4, 5, 6, 7]`

### 2. Not handling the base case
If every item were a list with no end, you'd get `RecursionError`.
The `else: result.append(item)` IS the base case.

### 3. Mutating the input list
Our function creates a NEW list — it doesn't modify the original.
This is good practice! (Pure function)
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **Any language** | `"Explain this JavaScript/Rust/Go code"` |
| **Algorithm focus** | `"Show Big-O complexity at each step"` |
| **Visual debugger** | `"Create an interactive step-through with ipywidgets"` |
| **Compare versions** | `"Show iterative vs recursive version side-by-side"` |

## 🔗 Related Recipes

- [Tutorial Generator](tutorial-generator.md) — build a full lesson around the concept
- [Quiz Maker](quiz-maker.md) — generate questions about the code

---

← [Back to Catalog](../../README.md#-recipe-catalog)
