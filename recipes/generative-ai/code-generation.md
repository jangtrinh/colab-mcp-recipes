# Recipe: Code Generation Assistant

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Category:** LLMs
> **Tags:** `codegen`, `llm`, `code-llama`, `programming`, `gpu`
> **Colab Advantage:** 🆓 Free GPU — code LLMs need 8+ GB VRAM

## 🎯 Goal

Run a **local code generation LLM** — generate code, explain functions, fix bugs, and write tests — all on Colab's GPU without API costs.

## 📝 Prompt Template

```
Using Colab MCP with GPU, create a code generation assistant notebook.

**Model:** [codellama/CodeLlama-7b-Instruct-hf | deepseek-coder]

1. Setup: Load model in 4-bit quantization. Verify GPU.
2. Code Generation: Generate code from natural language
   - "Write a Python function to merge two sorted arrays"
   - "Create a REST API with Flask for a todo app"
   - "Write a SQL query for top 10 customers by revenue"
3. Code Explanation: Explain complex code snippets
4. Bug Fixing: Identify and fix bugs in provided code
5. Test Generation: Write unit tests for given functions
6. Code Completion: Fill-in-the-middle completion
7. Benchmark: Compare output quality across prompts
```

## 💻 Key Output

```python
# Prompt: "Write a function to find the longest palindrome substring"
def longest_palindrome(s: str) -> str:
    if len(s) < 2: return s
    start, max_len = 0, 1
    for i in range(len(s)):
        for j in (i, i+1):  # odd and even length
            lo, hi = i, j
            while lo >= 0 and hi < len(s) and s[lo] == s[hi]:
                if hi - lo + 1 > max_len:
                    start, max_len = lo, hi - lo + 1
                lo -= 1; hi += 1
    return s[start:start + max_len]
# Generated in 1.2s | All test cases pass ✅
```

## 💡 Tips

| Variation | Add to prompt |
|-----------|---------------|
| **Multi-language** | `"Generate in Python, JavaScript, and Rust"` |
| **Docstrings** | `"Add comprehensive docstrings to all functions"` |
| **Refactoring** | `"Refactor this code for better performance"` |

## 🔗 Related: [Run Llama](run-llama.md) · [RAG Pipeline](rag-pipeline.md)

---
← [Back to Catalog](../../README.md#-recipe-catalog)
