# Role-Prompts

This repository contains exercises focused on **Persona Engineering**. The goal is to master the ability to steer an AI's tone, perspective, and expertise by assigning specific roles and styles.

## 📁 Project Structure
```text
role-prompts/
├── exercise_0/
│   └── hello.py          # Environment verification
├── exercise_1/
│   └── personas.md           # Multi-role simulation (Scientist/Journalist/Critic)
├── exercise_2/
│   └── mentoring.md          # Role-based code review and feedback
├── exercise_3/
│   └── tone_variation.md     # Controlling style for the same task
└── README.md
```

## ⚙️ Installation
1. Ensure Python 3.9+ is installed.

2. Clone the repository and navigate into the directory:
```bash
cd debug-control
```

3. Create and activate a virtual environment:
```bash
python -m venv venv
# macOS/Linux:
source venv/bin/activate
# Windows:
.\venv\Scripts\activate
```

4. Verify the environment:
```bash
python exercise_0/hello.py
```

## 🛠️ Exercises Overview

### Exercise 1: Simulating Multiple Roles
In this exercise, I explored how assigning specific personas—such as **Scientist**, **Journalist**, and **Critic**—fundamentally changes the model's perspective. By shifting roles, the AI adjusts its vocabulary, priorities, and level of technical detail, proving that persona framing is key to relevant outputs.

### Exercise 2: Role-Based Mentoring
I utilized a **Coding Mentor** persona to review a Python function. Unlike a standard error-fixer, the mentor persona provided encouraging, pedagogical feedback, explaining the "why" behind corrections like indentation and f-string usage to facilitate better learning.

### Exercise 3: Tone Variation
This task demonstrated the ability to control delivery style while keeping the objective identical. By toggling between **Friendly** and **Professional** tones for an interview invitation, I showed how explicit instructions can tailor a response to suit different organizational cultures.

## 📝 Key Insights
- Contextual Filtering: Roles like "Scientist" force the model to prioritize technical jargon and data.

- Tone Control: Explicit instructions (Friendly vs. Professional) can transform a response from a casual chat to a formal business document.

- Pedagogical Value: A "Mentor" role changes the AI from a simple solver into a teacher, improving the learning experience.



