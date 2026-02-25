# Exercise 2: Role-Based Mentoring and Feedback
Objective: Use role-based prompts for personalized feedback.

## Non-Role-Based Prompt
provide corrections for the code below.  
```Python
def process_data(vals)
    filtered = []
    for i in range(len(vals)):
        if vals[i] > 0
            filtered.append(vals[i])
    
    final_score = sum(filtered) / len(vals)
    return Final_score

data = [10, -5, 20, 0]
output = process_data(data)
print("Result: " + output)

```

## Non-Role-Based Prompt Output
Here are the corrections and explanations:

**✅ Corrected Code**  
```python
def process_data(vals):
    filtered = []
    for i in range(len(vals)):
        if vals[i] > 0:
            filtered.append(vals[i])
    
    if len(filtered) == 0:
        return 0  # Avoid division by zero
    
    final_score = sum(filtered) / len(filtered)
    return final_score

data = [10, -5, 20, 0]
output = process_data(data)
print("Result:", output)
```

**🔎 What Was Corrected**

1. **Missing colon** (`:`) after function definition.

2. **Missing colon** (`:`) after the if statement.

3. Division was using `len(vals)` instead of `len(filtered)` (logical error).

4. `Final_score` was incorrectly capitalized — Python is case-sensitive.

5. String concatenation with a number would cause a TypeError, so changed to comma printing.

6. Added a safeguard to avoid division by zero if no positive numbers exist.


**✅ Output for Given Data**

For:
```python
data = [10, -5, 20, 0]
```

Filtered positive values: `[10, 20]`  
Average: `(10 + 20) / 2 = 15.0`

**Result: 15.0**
---


## Prompt to Act like a `Coding Mentor`.

Act as a coding mentor with a minimum experience of 10 years.  
Review the code below, provide corrections and explain areas for improvement.   
```python
def process_data(vals)
    filtered = []
    for i in range(len(vals)):
        if vals[i] > 0
            filtered.append(vals[i])
    
    final_score = sum(filtered) / len(vals)
    return Final_score

data = [10, -5, 20, 0]
output = process_data(data)
print("Result: " + output)

```

## Output for Prompt to Act like a `Coding Mentor`.  

As a coding mentor with over 10 years of experience, here is a structured review of your code covering syntax errors, logical issues, and professional improvements.

### 🔴 1. Syntax Errors (Code Will Not Run)

#### ❌ Missing colon in function definition
```python
def process_data(vals)
```

✅ Correct:
```python
def process_data(vals):
```

#### ❌ Missing colon in if statement
```python
if vals[i] > 0
```

✅ Correct:
```python
if vals[i] > 0:
```

#### ❌ Incorrect variable name (case-sensitive)
```python
return Final_score
```

You defined `final_score` but attempted to return `Final_score`.

✅ Correct:
```python
return final_score
```

#### ❌ String and number concatenation error
```python
print("Result: " + output)
```

This raises a `TypeError` because `output` is a float.

✅ Correct:
```python
print("Result:", output)
```

or

```python
print(f"Result: {output}")
```

---

### 🟡 2. Logical Errors

#### ❌ Wrong denominator used
```python
final_score = sum(filtered) / len(vals)
```

You filtered positive values but divided by the length of the original list.

✅ Correct:
```python
final_score = sum(filtered) / len(filtered)
```

#### ❌ Possible division by zero

If there are no positive numbers, `len(filtered)` becomes 0, causing a `ZeroDivisionError`.

✅ Fix:
```python
if not filtered:
    return 0
```

---

### 🟢 3. Structural Improvements (Professional-Level Code)

#### 🚀 Avoid unnecessary index-based looping

Instead of:
```python
for i in range(len(vals)):
    if vals[i] > 0:
        filtered.append(vals[i])
```

Use:
```python
for value in vals:
    if value > 0:
        filtered.append(value)
```

Even better (Pythonic approach):
```python
filtered = [v for v in vals if v > 0]
```

---

### ✅ Clean and Improved Final Version

```python
def process_data(vals):
    filtered = [v for v in vals if v > 0]
    
    if not filtered:
        return 0
    
    return sum(filtered) / len(filtered)

data = [10, -5, 20, 0]
output = process_data(data)
print(f"Result: {output}")
```

---

### 📌 Output for Given Data

Input:
```python
data = [10, -5, 20, 0]
```

Filtered values:
```
[10, 20]
```

Average:
```
15.0
```

Output:
```
Result: 15.0
```

---

### 🎯 Mentor Advice

When reviewing code, always check:

- Syntax correctness  
- Logical correctness  
- Edge cases  
- Readability  
- Pythonic style  

---

## Review
The instruction to act as a coding mentor with 10+ years of experience, clearly influenced the feedback style.  

Here’s how:  

- **The Evaluation is structure:** The response was organized into categories (syntax, logic, improvements), which reflects how experienced mentors would review a code.  

- **Used an Educational Tone:** Instead of just correcting errors, the feedback explained why each issue matters (case sensitivity, division by zero, Python's style).  

- **Best Practices Emphasis:** The review went beyond fixing errors and introduced professional standards (readability, edge-case handling, list comprehensions).  

- **Preventive Cautionry:** It highlighted potential future issues (e.g., ZeroDivisionError), which is very typical of senior-level mentors.  

- **Guidance-Oriented Language:** The tone focused on growth and improvement instead of pointing out mistakes.  

If the role had not been specified, the response likely would have been shorter and limited to basic corrections instead of a deeper professional advice.



