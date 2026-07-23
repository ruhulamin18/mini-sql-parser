# Mini SQL Query Parser using Flex & Bison

A Mini SQL Query Parser developed using **Flex (Lexical Analyzer)** and **Bison (Parser Generator)** for the Compiler Design Lab course. The project performs lexical analysis and syntax parsing for basic SQL statements based on predefined grammar rules.

## 📌 Project Overview

This project demonstrates the implementation of a simple SQL parser that recognizes and validates SQL queries. Flex is used to tokenize the input, while Bison is used to parse the tokens according to SQL grammar rules.

## ✨ Features

- Lexical analysis using Flex
- Syntax parsing using Bison
- Supports basic SQL statements
- Detects syntax errors in invalid SQL queries
- Demonstrates compiler construction concepts

## 🛠️ Technologies Used

- C Programming
- Flex (Lex)
- Bison (Yacc)
- GCC Compiler

## 📂 Project Structure

```
Mini-SQL-Parser/
│── minisql.l          # Flex lexical analyzer
│── minisql.y          # Bison parser
│── README.md
└── docs/
    └── CD_Project_Report.pdf
```

## 🚀 How to Run

### Step 1: Generate Parser

```bash
bison -d minisql.y
```

### Step 2: Generate Lexer

```bash
flex minisql.l
```

### Step 3: Compile

```bash
gcc lex.yy.c minisql.tab.c -o minisql
```

### Step 4: Run

```bash
./minisql
```

## 📝 Example

### Input

```sql
SELECT name, age FROM students;
```

### Output

```
Valid SQL Query
```

---

### Invalid Input

```sql
SELECT FROM students;
```

### Output

```
Syntax Error
```

## 🎯 Learning Outcomes

- Lexical Analysis
- Syntax Analysis
- Context-Free Grammar (CFG)
- Parser Generation
- Compiler Design Fundamentals

## 👥 Team Members

- Md. Ruhul Amin
- Redwan Ahmed Rafi
- Jannatul Fardousi
- Jannatul Fardous Rangon
- Sumaiya Yeasmin

## 📚 Course Information

**Course:** CSE 314 – Compiler Design Lab  
**Department:** Computer Science & Engineering  
**University:** Daffodil International University

## 📄 License

This project is developed for academic and educational purposes.