# tiny-language-semantic-analyzer
Python-based semantic analyzer for TINY language using compiler design concepts.
# Semantic Analyzer for TINY Language

A Python-based semantic analyzer developed as a **Compiler Design Project Based Learning (PBL)** project at Brainware University.

## About the Project

The Semantic Analyzer for TINY Language checks whether a grammatically correct program is also semantically meaningful.

It detects problems such as undeclared variables, duplicate declarations, type mismatches, and variables used before assignment.

The project uses a variant of the TINY programming language with explicit `int` and `bool` declarations.

## Features

- Regular-expression-based lexical analysis
- Recursive-descent parsing
- Abstract Syntax Tree (AST) generation
- Symbol table construction
- Type checking for `int` and `bool`
- Detection of undeclared and redeclared variables
- Detection of possible use-before-assignment
- Unused-variable warnings
- Division-by-zero detection
- Line-numbered error and warning messages
- Error recovery to reduce unnecessary follow-up messages

## Technologies Used

- **Programming Language:** Python
- **Concepts:** Compiler Design, Lexical Analysis, Syntax Analysis, Semantic Analysis
- **Python Modules:** `re`, `argparse`, `unittest`
- **External Packages:** None

## Project Scope

The analyzer supports:
- Variable declarations
- Assignment statements
- Read and write statements
- If-then-else statements
- Repeat-until statements
- Arithmetic and Boolean expressions

**Note:** This project performs semantic analysis only. It does not generate machine code or intermediate code.

## Testing and Results

The project was tested using six TINY programs containing 13 deliberately introduced faults.

- All 13 seeded faults were detected.
- No false alarms were reported on the two correct programs.
- All 19 unit tests passed.
- Error recovery helped prevent unnecessary cascading error messages.

## Limitations

- Supports only `int` and `bool` types.
- Uses a single global scope.
- Stops at the first syntax error.
- Does not generate code.
- Does not currently support procedures, arrays, or nested scopes.

## Future Improvements

- Add more data types.
- Support procedures and nested scopes.
- Improve syntax error recovery.
- Generate three-address code.
- Develop an editor plugin or web interface.

## Project Information

**Project Title:** Semantic Analyzer for TINY Language  
**Subject:** Compiler Design (BTS50114)  
**University:** Brainware University  
**Department:** Computer Science & Engineering  
**Group:** 13

### Team Members

- Kumkum Roy
- Prem Kumar
- Farzil Hai
- Pritam Ghosh

---

**Academic Project – Brainware University**
