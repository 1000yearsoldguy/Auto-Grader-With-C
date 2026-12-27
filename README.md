# Auto-Grader-With-C
Here’s a complete **README.md** draft tailored for your GitHub repository that contains the `Assignment.c` code and `marks.txt` input file. It explains the purpose, usage, and structure clearly:

---

# 📝 Automatic Grading System (CGPA Calculator in C)

## 📌 Project Overview
This project implements an **automatic grading system in C** that:
- Reads student marks from an input file (`marks.txt`).
- Calculates **grade points** for each subject based on marks.
- Computes the **CGPA (Cumulative Grade Point Average)**.
- Generates **individual grade sheets** as separate text files named after each student’s ID.

It demonstrates practical use of:
- File handling in C  
- Structures for organizing student data  
- Conditional logic for grade point calculation  
- String manipulation for file naming  

---

## ⚙️ Features
- Input student marks from a text file.
- Automatic grade point calculation using a defined scale.
- CGPA computation for each student.
- Output stored in **student ID–wise text files**.
- Modular functions for clarity and reusability.

---

## 📂 Input Format
- Input file: `marks.txt`
- First line: Number of students (`n`)
- Next `n` lines: Each line contains  
  `StudentID BanglaMarks EnglishMarks MathMarks`

**Example:**
```
3
011234001 75 82 90
011234002 60 55 70
011234003 88 92 85
```

---

## 📄 Output Format
For each student, a text file named `<StudentID>.txt` is generated containing:
- Student ID
- Marks in Bangla, English, and Math
- Grade points for each subject
- Final CGPA

**Example Output (`011234001.txt`):**
```
Student Id: 011234001
Bangla: 75 (3.75)
English: 82 (4.00)
Math: 90 (4.00)
```

---

## 🛠️ Implementation Details
- **Source file:** `Assignment.c`
- **Structure:** `struct student_marks` stores student ID and marks.
- **Functions:**
  - `calc_grade(int mark)` → returns grade point based on marks.
  - `make_gradesheet(struct student_marks st[])` → generates student-wise grade sheet files.

---

## 🚀 Getting Started

### 1. Compile the Program
### 2. Run the Program
### 3. Output
- The program reads `marks.txt`.
- Creates separate `.txt` files for each student ID containing their grades and CGPA.

---

## 📂 Repository Structure
```
├── Assignment.c   # Source code
├── Sample input/marks.txt      # Input file with student marks
└── README.md      # Documentation
```

---

## 🧑‍💻 Contributing
Contributions are welcome!  
1. Fork the repository.  
2. Create a new branch for your feature or fix.  
3. Commit with clear messages.  
4. Open a Pull Request.  
