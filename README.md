# Automatic-Grader

## 🎯 Objective
The purpose of this assignment is to build an **automatic grading system in C** that:
- Reads student data from an input file (`marks.txt`).
- Processes marks for multiple subjects (Bangla, English, Math).
- Calculates **CGPA** (Cumulative Grade Point Average) based on subject grades.
- Generates **individual grade sheets** for each student, saved as separate text files named after their student IDs.

---

## 📂 Input Specification
- Input file: `marks.txt`
- Format:
  - First line: An integer `n` → total number of students.
  - Next `n` lines: Each line contains:
    - Student ID (string)
    - Marks in Bangla (integer)
    - Marks in English (integer)
    - Marks in Math (integer)

**Example:**
```
3
011234001 75 82 90
011234002 60 55 70
011234003 88 92 85
```

---

## 📄 Output Specification
- For each student, generate a text file named after their **student ID** (e.g., `011234001.txt`).
- Each file should contain:
  - Student ID
  - Marks in Bangla, English, and Math
  - Grade points for each subject
  - Final **CGPA**

**Example Output (`011234001.txt`):**
```
Student ID: 011234001
Bangla: 75 → Grade Point: 3.0
English: 82 → Grade Point: 3.5
Math: 90 → Grade Point: 4.0
CGPA: 3.5
```

---

## 🛠️ Implementation Details
- Code must be written in `assign.c`.
- A **structure** is provided to store student marks and grade points.
- Two functions need to be completed:
  1. **Grade Point Calculation Function**  
     - Input: Marks (integer)  
     - Output: Grade Point (float, e.g., 4.0, 3.5, 3.0, etc.)  
     - Suggested mapping:  
       - 80–100 → 4.0  
       - 70–79 → 3.5  
       - 60–69 → 3.0  
       - 50–59 → 2.5  
       - Below 50 → 0.0  

  2. **Gradesheet Generation Function**  
     - Input: Student structure data  
     - Output: Individual text file with marks, grade points, and CGPA  

- Use string functions like `strcpy` and `strcat` to handle file naming with student IDs.

---

## ⚙️ Instructions
1. Write your code in `assign.c`.
2. Compile using:
   ```bash
   gcc -o grading assign.c
   ```
3. Run the program:
   ```bash
   ./grading
   ```
4. The program will read `marks.txt` and generate grade sheets automatically.
