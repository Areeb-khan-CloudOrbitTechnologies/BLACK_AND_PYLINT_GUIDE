# 🧾 Code Quality Tools in Python — Black & Pylint Documentation

### **Purpose**
To explain the setup, configuration, and best practices of using **Black** (code formatter) and **Pylint** (linter) in Python projects with **VS Code** and **virtual environments**.  
These tools help maintain clean, consistent, and professional Python code that follows **PEP 8** standards.

---

## ⚙️ Introduction
Writing high-quality code isn’t just about logic — it’s also about readability, consistency, and maintainability.

Two of the most important tools for this are:

| Tool | Type | Purpose |
|------|------|----------|
| **Black** | Formatter | Automatically formats Python code according to PEP 8. |
| **Pylint** | Linter | Analyzes code for errors, warnings, and style issues. |

✅ **In short:**
- Use **Black** to format code  
- Use **Pylint** to check logic and style  
Together, they ensure your code is both beautiful **and** correct.

---

## 🧩 Part 1 — Black (Python Formatter)

### 🧠 What is Black?
- Black is an automatic code formatter for Python.  
- It reformats your code to follow **PEP 8** (the official Python style guide).  
- It does **not** change your logic — only spacing, indentation, and line breaks.  
- You can use it inside **VS Code** or directly from the **terminal**.

---

## 🪜 Step-by-Step Setup for Black in VS Code

### 🧩 Step 1 — Open Your Python File
1. Open **VS Code**  
2. Create a file, e.g. `test_black.py`  
```python
def add(a,b):return a+b
print(add(2,3))
```

---

### 🧩 Step 2 — Install Python Extension in VS Code
1. Press **Ctrl + Shift + X**  
2. Search for **Python (by Microsoft)**  
3. Click **Install**  

💡 *This enables Python IntelliSense, linting, and formatting support in VS Code.*

---

### 🧩 Step 3 — Install Black
Open the terminal in VS Code (**Ctrl + ~**) and run:

```bash
pip install black
```

✅ Once done, you’ll see something like:
```
Successfully installed black-<version>
```

💡 **Safer Option (for virtual environments):**
```bash
python -m pip install black
```
This ensures Black installs in the same Python environment that VS Code is using.

---

### 🧩 Step 4 — Configure Black in VS Code
Open Command Palette (**Ctrl + Shift + P**) →  
Type: **Preferences: Open Settings (JSON)**  
Then add this configuration:

```json
{
    "workbench.editor.empty.hint": "hidden",
    "python.formatting.provider": "black",
    "editor.formatOnSave": true
}
```

✅ **Explanation**
- `"python.formatting.provider": "black"` → sets Black as default formatter.  
- `"editor.formatOnSave": true` → formats automatically when you save the file.

---

### 🧩 Step 5 — Test Black
Write messy code:
```python
def say_hi(name ): print("hello",name)
```

💾 Save the file (**Ctrl + S**) → Black automatically reformats it to:
```python
def say_hi(name):
    print("hello", name)
```

✅ Black is working correctly!

---

### 🧩 Step 6 — Run Black Manually (Optional)
To format using terminal:
```bash
black test_black.py
```

Or format an entire folder:
```bash
black .
```

---

## 💡 Best Practices for Black

| Action | Why |
|--------|-----|
| `pip install black` | Installs the formatter |
| Add JSON settings | Tells VS Code to use Black |
| `"editor.formatOnSave": true` | Automatically formats on every save |
| Install inside venv | Ensures compatibility with project interpreter |

---

## 🧠 pyenv + venv Workflow (Recommended Professional Setup)

| Step | Command | Purpose |
|------|----------|----------|
| 1 | `pyenv local 3.10.5` | Select Python version |
| 2 | `python -m venv venv` | Create virtual environment |
| 3 | `venv\Scripts\activate` | Activate environment |
| 4 | Select interpreter in VS Code | Ensure VS Code uses correct venv |
| 5 | `python -m pip install black` | Install Black in that environment |

⚠️ **Important:**  
Black must be installed in the same environment that VS Code uses as the interpreter.

---

## 🧠 Part 2 — Pylint (Python Linter)

### 🧩 What is Pylint?
- Pylint is a static code analysis tool that checks for:
  - Errors (syntax, undefined variables)  
  - Style issues (naming, indentation)  
  - Bad practices (unused imports, redundant code)  
  - Suggestions for improvement (refactoring, readability)
- It provides a **code quality score out of 10**.

---

## 🪜 Step-by-Step Setup for Pylint in VS Code

### 🧩 Step 1 — Install Pylint
Open terminal and run:
```bash
python -m pip install pylint
```

✅ Safer than plain `pip install pylint` since it installs in the correct environment.

---

### 🧩 Step 2 — Configure VS Code
Open settings (**Ctrl + ,**) or `.vscode/settings.json`  
Add:
```json
{
    "workbench.editor.empty.hint": "hidden",
    "editor.formatOnSave": true,
    "python.formatting.provider": "black",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true
}
```

✅ Enables both **Black (formatter)** and **Pylint (linter)**.

---

### 🧩 Step 3 — Test Setup
Create a file `test_pylint.py`:
```python
def greet(name):
    print(f"my name is {name}")

greet("Areeb")
```

💾 Save → Black formats code.

Run Pylint manually:
```bash
pylint test_pylint.py
```

You might see messages like:
```
C0114: Missing module docstring
C0116: Missing function or method docstring
```

✅ **Pylint message types:**

| Code | Type | Meaning |
|------|------|----------|
| C | Convention | Style issue |
| W | Warning | Possible bug |
| E | Error | Definite issue |
| R | Refactor | Code can be improved |
| F | Fatal | Cannot continue |

---

### 🧩 Step 4 — Fix Warnings
Add proper docstrings:
```python
"""This script demonstrates greeting and addition functions."""

def greet(name):
    """Prints a greeting message."""
    print(f"My name is {name}")

def add(x, y):
    """Returns the sum of two numbers."""
    return x + y

greet("Areeb")
```

✅ Now you’ll get:
```
Your code has been rated at 10.00/10
```

---

## 💡 Real-World Use of Pylint

| Where | What Happens |
|--------|---------------|
| Local (VS Code) | Live linting shows issues in editor |
| Pre-commit hooks | Prevents bad code before committing |
| CI/CD pipelines | Runs automatically during testing/deployment |

---

## 🧩 Combined Black + Pylint Workflow

| Step | Action | Tool | Result |
|------|---------|------|--------|
| 1 | Install tools via pip | Both | Tools ready |
| 2 | Add JSON config in VS Code | — | Setup complete |
| 3 | Write or edit code | Black | Auto-format on save |
| 4 | Save file | Pylint | Logic and style issues shown |
| 5 | Fix warnings | You | Code quality improves |

---

## 💬 Comments vs Docstrings

| Feature | `# comment` | `"""docstring"""` |
|----------|--------------|------------------|
| Purpose | Developer notes | Official documentation |
| Position | Anywhere | First line of function/class/module |
| Read by Python? | ❌ No | ✅ Yes (`__doc__`, `help()`) |
| Checked by tools | ❌ No | ✅ Yes (Pylint, IDEs) |

✅ Use `#` for inline notes  
✅ Use `"""docstrings"""` for describing functions or modules  

Example:
```python
"""This module contains greeting functions."""

def greet(name):
    """Print the user's name."""
    # f-string includes variable directly
    print(f"My name is {name}")
```

---

## 🧠 Pro Tip — Global Requirements File
Create a file `~/.global_requirements.txt`:
```
black
pylint
requests
```

Then install them in any new environment:
```bash
pip install -r ~/.global_requirements.txt
```

---

## ✅ Final Summary

| Tool | Role | Runs When | Purpose |
|------|------|------------|----------|
| **Black** | Formatter | On Save | Formats code automatically |
| **Pylint** | Linter | On Save / Run | Checks for errors & style issues |
| **pyenv / venv** | Environment | — | Keeps setup isolated |
| **VS Code JSON** | Config | Once | Enables auto-format & lint |

---

## 💬 One-Line Summary
🖤 Black makes your code beautiful.
🧠 Pylint makes your code correct.


🖤 **Black makes your code beautiful.**  
🧠 **Pylint makes your code correct.**
