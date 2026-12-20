Lexical Analyser in C
Overview

The Lexical Analyser is a modular, command-line application developed in C that reads and analyses C source files (.c). It scans the source code, identifies and classifies lexical tokens, and performs basic static analysis to detect common syntax and structural anomalies.

The project demonstrates fundamental compiler design concepts, including lexical analysis, token recognition, comment handling, and error detection.

Features
1. Input Validation
Validates the number of command-line arguments (argc == 2).
Accepts only files with the .c extension.
Displays appropriate usage instructions when invalid arguments are provided.
Handles file-opening errors gracefully.
2. Lexical Tokenization

The analyser recognizes and classifies the following token categories:

Preprocessor Directives: Identifies lines beginning with #, such as #include and #define.
Keywords: Recognizes all 32 standard C keywords, including int, char, float, if, else, while, return, struct, typedef, and others.
Identifiers: Detects variable names, function names, and other identifiers beginning with an alphabetic character or underscore (_).
Numeric Literals: Recognizes integer, floating-point, and scientific notation values (e/E).
String and Character Literals: Identifies double-quoted strings and single-quoted characters, including basic escape sequences.
Delimiters: Recognizes punctuation symbols such as ;, ,, (, ), {, }, [ and ].
Operators: Identifies single-character and multi-character operators, including arithmetic, relational, logical, assignment, and bitwise operators.
Comment Handling: Detects and ignores single-line (//) and multi-line (/* ... */) comments while maintaining accurate line tracking.
3. Static Analysis and Error Detection

After tokenization, the analyser performs additional checks to identify potential syntax and structural issues:

Missing Semicolons: Detects suspected missing semicolons (;) and reports the corresponding line numbers. Block-header keywords such as if, else, for, while, switch, and do are excluded from these checks.
Unmatched Parentheses: Detects unmatched opening and closing parentheses (( and )).
Unmatched Square Brackets: Identifies unmatched opening and closing square brackets ([ and ]).
Unmatched Curly Braces: Detects missing or extraneous opening and closing curly braces ({ and }).
Unterminated String Literals: Reports string literals that are not properly closed.
Unterminated Multi-line Comments: Detects block comments that have an opening delimiter (/*) but no corresponding closing delimiter (*/).

Diagnostics include relevant line numbers to help locate potential issues in the source code.

Repository Structure
text
Lexical-Analyser/
│
├── main.c              # Application entry point and argument validation
├── analyser.h          # Header file containing constants, structures,
│                       # enumerations, and function declarations
├── analyser.c          # Core lexical analysis and diagnostic logic
└── test_program.c      # Sample C program for testing the analyser

File Descriptions
File	Description
main.c	Handles command-line argument validation and invokes the lexical analyser.
analyser.h	Declares constants (MAX_LEN, KEYWORD_COUNT), status enumerations, the analyser structure, and function prototypes.
analyser.c	Implements file handling, token recognition, classification, and diagnostic checks.
test_program.c	Contains a sample C program with an intentional missing semicolon to demonstrate error detection.
Build and Execution
1. Compilation

Compile the project using GCC:

bash
gcc main.c analyser.c -o lexical_analyser

2. Execution

Run the executable by providing a C source file as a command-line argument:

bash
./lexical_analyser test_program.c

3. Example

To test the analyser, use the provided test_program.c file. It contains an intentional missing semicolon, allowing you to observe how the analyser identifies and reports potential syntax issues.

Technologies Used
Programming Language: C
Compiler: GCC
Concepts: Lexical Analysis, Tokenization, File Handling, String Processing, Static Analysis, and Error Detection.
Project Objective

The primary objective of this project is to understand the initial phase of compiler design by implementing a basic lexical analyser in C. It provides practical experience in scanning source code, recognizing different token types, managing comments and literals, tracking line numbers, and detecting common syntax-related anomalies.

Note: This project performs basic lexical analysis and static diagnostic checks. It is not a complete C compiler and does not guarantee detection of every syntax or semantic error.
