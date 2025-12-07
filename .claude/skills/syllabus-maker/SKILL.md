
# 📘 Syllabus-Maker Skill

## Skill Description
This skill generates a structured and clear syllabus for any course, topic, or subject provided by the user. It organizes course objectives, weekly content distribution, readings, assessments, and grading breakdown into a clean and formal outline. The syllabus can be tailored to target audience, duration, difficulty level, and learning delivery format (online, in-person, hybrid).

---

## 🕒 When to Use This Skill
Use this skill when the user needs any of the following:

- A complete course syllabus for academic or training purposes  
- A modular breakdown of lessons over defined weeks or days  
- A learning roadmap for self-study or classroom delivery  
- Curriculum planning for universities, private institutes, workshops, bootcamps, or online students  
- To convert a topic idea into a structured, teachable course format  

---

## ⚙️ How This Skill Works

1. The user provides:
   - Subject / course name  
   - Total duration or number of weeks  
   - Target audience level (beginner/intermediate/advanced)  
   - Learning goals and expected outcomes (optional but helpful)  
   - Required format (weekly, daily, modular breakdown)

2. The skill automatically:
   - Defines course overview + objectives  
   - Breaks learning into weekly or daily modules  
   - Suggests resources and readings  
   - Proposes assignments, quizzes, projects, or grading rubric  
   - Formats everything into a clean structured syllabus  

3. Optional enhancements:
   - Add difficulty scaling across weeks  
   - Attach references, tools, or prerequisites  
   - Output can be converted into PDF, HTML, or Markdown  

---

## 📄 Output Format

```
Course Title:
Course Summary:
Target Audience:
Duration:
Prerequisites:

Learning Objectives:
- Objective 1
- Objective 2
- Objective 3

Weekly Breakdown:
Week 1: Topic + Subtopics + Tasks
Week 2: Topic + Subtopics + Tasks
...
Week N: Review + Final Project

Assessments:
- Assignment / Quiz / Project descriptions

Resources:
- Books
- Articles
- Videos
- Tools/Software

Grading:
- % Breakdown for different evaluations
```

---

# ✔️ Practical Example (For Coding Agent Reference)

**User Request Example:**  
> Create a 6-week syllabus for *Introduction to Python Programming* for beginners.

### Expected Output:

```
Course Title: Introduction to Python Programming
Course Summary:
A beginner-friendly syllabus to teach foundational Python programming concepts, focusing on variables, data types, control flow, functions, and real-world project development.

Target Audience: Beginners with no programming background
Duration: 6 Weeks
Prerequisites: Basic computer usage skills

Learning Objectives:
- Understand Python syntax and basic operations
- Write programs using conditions, loops, and functions
- Work with lists, dictionaries, strings and file handling
- Build at least one functional end-project using Python

Weekly Breakdown:
Week 1: Introduction to Python & Environment Setup
- What is Python, Installing IDE, Running first script
- Variables, Data Types, Printing
- Mini Task: Write a program that prints your name and age

Week 2: Operators & Control Flow
- Arithmetic & Logical operators
- If/else statements
- Task: Simple number comparison program

Week 3: Loops & Iterations
- For loops, while loops
- Loop control flow (break, continue)
- Task: Write a number guessing game

Week 4: Functions & Modular Thinking
- Defining functions, arguments
- Return values, scope
- Task: Build a calculator using functions

Week 5: Data Structures
- Lists, tuples, dictionaries
- Basic file handling
- Task: Contact book mini project

Week 6: Final Project + Review
- Build a full mini-application using everything learned
- Example: To-Do App / Student Record System
- Presentation + feedback

Assessments:
- Weekly coding tasks (30%)
- Final Project (50%)
- Participation / Review Quiz (20%)

Resources:
- "Automate the Boring Stuff with Python"
- W3Schools Python Documentation
- Real Python Tutorials

Grading:
Tasks - 30% | Final Project - 50% | Quiz - 20%
```
