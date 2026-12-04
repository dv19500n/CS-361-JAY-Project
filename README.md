# CS-361-JAY-Project
A Java-based compiler for the **JAY** programming Language. This project includes a lexical analyzer that tokenizes the code and a recursive descent parser that constructs an Abstract Syntax Tree.

## Supported JAY Grammar & Features
* **Types**: int,  boolean
* **Keywords**: boolean, else, if, int, main, void, while
* **Identifier**: must start with a letter and can be followed by another letter or digit
* **Operators**:
  * Arithmetic: +, -, *, /
  * Relational: <, <=, >, >=, ==, !=
  * Logical: &&, ||, !
  * Assignment: =
* **Separator**: (, ), {, }, :, ,
* **Comments**: Anything after '//' will be a comment
* **Loops**: Can handle if and while loops
