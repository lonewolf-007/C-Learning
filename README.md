# C Learning – Basics (Day 0–1)

This repository documents my **initial learning phase of the C programming language** using **Linux (Ubuntu)**, **GCC**, and **VS Code**.

The focus so far is on understanding the **core building blocks of C**: program structure, variables, constants, comments, and keywords.

---

## 📁 Folder Structure

```
C_LEARNING/
├── day-0/
│   └── hello.c        // First C program
├── day-1/
│   └── variable.c     // Variables, constants, printf
└── README.md
```

---

## 🧱 C Program Blueprint (Mental Model)

```
+----------------------+
|   #include <stdio.h> |  → Import declarations
+----------------------+
            |
            v
+----------------------+
|     int main()       |  → Program entry point
+----------------------+
            |
            v
+----------------------+
|   Declarations       |  → int, float, char
+----------------------+
            |
            v
+----------------------+
|   Statements         |  → assignments, printf
+----------------------+
            |
            v
+----------------------+
|     return 0;        |  → Exit status to OS
+----------------------+
```

---

## 🔹 Variables

Variables are **named memory locations** used to store data.

```c
int a = 2;
float b = 4.11;
char c = 'g';
```

* Must be declared before use
* Type decides memory size and behavior

---

## 🔹 Constants

Constants store values that **must not change**.

```c
const int MAX = 100;
```

* Must be initialized at declaration
* Cannot be modified later

---

## 🔹 Comments

Comments are ignored by the compiler and used for readability.

```c
// Single-line comment

/*
   Multi-line
   comment
*/
```

---

## 🔹 Keywords

Keywords are **reserved words** in C and cannot be used as identifiers.

Examples:

```c
int, float, char, return, const, if, else, while, for
```

---

## ▶️ Compile and Run

```bash
gcc filename.c -o filename
./filename
```

---

## 🎯 Current Status

* C setup completed
* Program structure understood
* Variables, constants, comments, and keywords covered

**Next:** operators, expressions, and input (`scanf`).
