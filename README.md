![image](https://github.com/vinayphopare/Lexical-Analyser-C/blob/main/Gemini_Generated_Image_500b816274fa776f%20(1).png?raw=true)
# 🔍 Lexical Analyser in C

## 📌 Overview

The Lexical Analyser is a modular command-line application developed in C that reads C source files (`.c`), identifies and classifies lexical tokens, and performs basic static analysis to detect common syntax and structural errors.

## ✨ Features

### 1. 🛡️ Input Validation
- Validates command-line arguments (`argc == 2`).
- Accepts only files with the `.c` extension.
- Displays usage instructions for invalid arguments and handles file-opening errors.

### 2. 🔤 Lexical Tokenization
Identifies and classifies the following token types:

- **Preprocessor Directives:** Lines beginning with `#`, such as `#include` and `#define`.
- **Keywords:** All 32 standard C keywords.
- **Identifiers:** Names beginning with an alphabetic character or underscore (`_`).
- **Numeric Literals:** Integers, floating-point numbers, and scientific notation (`e`/`E`).
- **String and Character Literals:** Double-quoted strings and single-quoted characters, including basic escape sequences.
- **Delimiters:** `;`, `,`, `(`, `)`, `{`, `}`, `[` and `]`.
- **Operators:** Single-character and multi-character operators, including arithmetic, relational, logical, assignment, and bitwise operators.
- **Comment Handling:** Detects and ignores single-line (`//`) and multi-line (`/* ... */`) comments while maintaining accurate line counts.

### 3. ⚠️ Static Analysis and Error Detection
Reports potential syntax and structural issues after tokenization:

- **Missing Semicolons:** Detects suspected missing semicolons and reports line numbers, excluding block headers such as `if`, `else`, `for`, `while`, `switch`, and `do`.
- **Unmatched Parentheses:** Detects unmatched opening and closing parentheses.
- **Unmatched Square Brackets:** Identifies unmatched opening and closing square brackets.
- **Unmatched Curly Braces:** Detects missing or extra opening and closing braces.
- **Unterminated Strings:** Reports string literals without closing quotation marks.
- **Unterminated Comments:** Detects multi-line comments without a closing delimiter.

## 📁 Repository Structure

```text
Lexical-Analyser/
│
├── main.c              # Entry point and argument validation
├── analyser.h          # Constants, structures, enums and prototypes
├── analyser.c          # Tokenization and diagnostic implementation
└── test_program.c      # Sample C program for testing
```

## ⚙️ Build and Execution

### Compilation
Compile the project using GCC:

```bash
gcc main.c analyser.c -o lexical_analyser
```

### Execution
Run the analyser by providing a C source file:

```bash
./lexical_analyser test_program.c
```

The provided `test_program.c` contains an intentional missing semicolon to demonstrate error detection and reporting.

## 🛠️ Technologies and Concepts

- **Programming Language:** C
- **Compiler:** GCC
- **Concepts:** Lexical Analysis, Tokenization, File Handling, String Processing, Comment Handling, Line Tracking, Static Analysis, and Error Detection.

## 🎯 Project Objective

To understand the fundamentals of compiler design by implementing a basic lexical analyser that scans C source code, recognizes different token categories, and detects common syntax and structural anomalies.

> **Note:** This project performs basic lexical analysis and static diagnostic checks. It is not a complete C compiler and does not detect every possible syntax or semantic error.

---
⭐ Developed as a practical implementation of compiler design fundamentals using C.
