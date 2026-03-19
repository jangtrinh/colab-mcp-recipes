# Recipe: Quiz Maker

> **Difficulty:** 🟢 Beginner · **Time:** ~5 min · **Category:** Education
> **Tags:** `quiz`, `assessment`, `mcq`, `auto-grade`, `teaching`

## 🎯 Goal

Auto-generate **coding quizzes** with multiple-choice questions, code-completion challenges, and output-prediction exercises — complete with auto-grading and detailed explanations.

## 📋 Prerequisites

- Colab MCP connected to your AI agent ([setup guide](../../setup/))
- A topic or codebase to quiz on

## 📝 Prompt Template

```
Using Colab MCP, create an auto-graded coding quiz notebook.

**Topic:** [TOPIC, e.g. "Python List Comprehensions"]
**Level:** [beginner | intermediate | advanced]
**Questions:** [NUMBER, e.g. 10]

1. **Quiz Header**
   - Title, topic, difficulty level
   - Instructions (how to take the quiz)
   - Estimated time: [X] minutes

2. **Question Types** (mix these):
   - **Multiple Choice** (4 options, 1 correct)
   - **Output Prediction** (what does this code print?)
   - **Bug Finding** (spot the error in this code)
   - **Code Completion** (fill in the blank)
   - **True/False** with explanation required

3. **Each Question Must Have:**
   - Clear problem statement
   - Code snippet (if applicable)
   - Answer options or input space
   - Difficulty tag (easy/medium/hard)

4. **Auto-Grading**
   - Function to collect and grade answers
   - Instant feedback for each question
   - Detailed explanation for correct answer
   - Score summary with percentage

5. **Results Analysis**
   - Score breakdown by question type
   - Weak areas identified
   - Study recommendations

Format questions with clear numbering and visual separation.
Use IPython widgets for interactive answer selection if possible.
```

## 💻 Example Output

### Cell 1: Quiz Setup

```python
from IPython.display import display, HTML, Markdown
import ipywidgets as widgets

quiz_answers = {}
correct_answers = {}

def create_mcq(q_num, question, options, correct, explanation, difficulty="medium"):
    """Create an auto-graded multiple choice question."""
    colors = {"easy": "#22c55e", "medium": "#f59e0b", "hard": "#ef4444"}

    display(HTML(f"""
    <div style="border:1px solid #e2e8f0; border-radius:12px; padding:20px; margin:15px 0;
                background:#f8fafc;">
      <div style="display:flex; justify-content:space-between; margin-bottom:10px;">
        <strong>Question {q_num}</strong>
        <span style="background:{colors[difficulty]}; color:white; padding:2px 8px;
                      border-radius:4px; font-size:12px;">{difficulty.upper()}</span>
      </div>
      <p>{question}</p>
    </div>
    """))

    radio = widgets.RadioButtons(
        options=options,
        description='Answer:',
        style={'description_width': 'initial'},
        layout=widgets.Layout(width='100%')
    )

    check_btn = widgets.Button(description="Check Answer", button_style='primary')
    output = widgets.Output()

    def on_check(b):
        with output:
            output.clear_output()
            selected = radio.value
            quiz_answers[q_num] = selected
            if selected == options[correct]:
                print(f"✅ Correct! {explanation}")
            else:
                print(f"❌ Wrong. The answer is: {options[correct]}")
                print(f"💡 {explanation}")

    check_btn.on_click(on_check)
    correct_answers[q_num] = options[correct]

    display(radio, check_btn, output)
```

### Cell 2: Sample Questions

```python
# Question 1
create_mcq(1,
    "What is the output of: <code>[x**2 for x in range(5)]</code>",
    ["[0, 1, 4, 9, 16]", "[1, 4, 9, 16, 25]",
     "[0, 2, 4, 6, 8]", "[1, 2, 3, 4, 5]"],
    correct=0,
    explanation="range(5) gives [0,1,2,3,4], and x**2 squares each value.",
    difficulty="easy"
)

# Question 2
create_mcq(2,
    "Which list comprehension filters even numbers from 1-10?",
    ["[x for x in range(1,11) if x % 2]",
     "[x for x in range(1,11) if x % 2 == 0]",
     "[x % 2 for x in range(1,11)]",
     "[x for x in range(1,11) if x / 2]"],
    correct=1,
    explanation="x % 2 == 0 checks if x is divisible by 2 (even).",
    difficulty="easy"
)

# Question 3 — Bug Finding
create_mcq(3,
    """Find the bug:
<pre>matrix = [[1,2], [3,4], [5,6]]
flat = [x for row in matrix for x in rows]</pre>""",
    ["'matrix' should be 'matrices'",
     "'rows' should be 'row'",
     "'for row in matrix' should come second",
     "Missing 'if' clause"],
    correct=1,
    explanation="The variable is named 'row' (singular) in the for clause, "
               "but 'rows' (plural) is used in the inner loop. Should be 'row'.",
    difficulty="medium"
)
```

### Cell 3: Auto-Grading

```python
def grade_quiz():
    """Calculate and display quiz results."""
    correct = sum(1 for q, a in quiz_answers.items()
                  if a == correct_answers.get(q))
    total = len(correct_answers)
    pct = (correct / total) * 100 if total > 0 else 0

    grade = "A+" if pct >= 95 else "A" if pct >= 90 else "B" if pct >= 80 \
            else "C" if pct >= 70 else "D" if pct >= 60 else "F"

    display(HTML(f"""
    <div style="text-align:center; padding:30px; background:#1e293b;
                border-radius:16px; margin:20px 0;">
      <h2 style="color:white; margin:0;">Quiz Results</h2>
      <div style="font-size:48px; font-weight:bold;
                  color:{'#22c55e' if pct >= 70 else '#ef4444'}; margin:10px 0;">
        {correct}/{total}
      </div>
      <div style="color:#94a3b8; font-size:18px;">
        Score: {pct:.0f}% — Grade: {grade}
      </div>
    </div>
    """))

grade_quiz()
```

## 💡 Tips & Variations

| Variation | Add to prompt |
|-----------|---------------|
| **From codebase** | `"Generate questions based on [GITHUB_REPO] code"` |
| **Timed quiz** | `"Add a countdown timer (10 min total)"` |
| **Adaptive** | `"If student gets Q1 wrong, make Q2 easier"` |
| **Export** | `"Export questions as JSON for LMS import (Moodle/Canvas)"` |
| **Leaderboard** | `"Save scores to Google Sheet for class leaderboard"` |

## 🔗 Related Recipes

- [Tutorial Generator](tutorial-generator.md) — teach before quizzing
- [Code Explainer](code-explainer.md) — explain wrong answers in depth

---

← [Back to Catalog](../../README.md#-recipe-catalog)
