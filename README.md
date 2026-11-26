# Simple Calculator (Java Swing)

A basic GUI calculator built with Java Swing and AWT.

## Features
- Addition, subtraction, multiplication and division
- Clear (C) button to reset the calculator
- Divide-by-zero handling ("Cannot divide by zero")
- Read-only display field with a 4x4 button grid

## Requirements
- Java Development Kit (JDK) 8 or higher

## How to Compile and Run
1. Open a terminal in the project folder.
2. Compile:
   ```
   javac CalculatorGUI.java
   ```
3. Run:
   ```
   java CalculatorGUI
   ```

## How to Use
1. Click number buttons to enter the first number.
2. Click an operator (+, -, *, /).
3. Enter the second number.
4. Click `=` to see the result.
5. Click `C` to clear and start over.

## Project Structure
```
CalculatorGUI/
├── CalculatorGUI.java
└── README.md
```

## Known Limitations
- No decimal point button
- Supports one operation at a time (no chained calculations)
- Pressing an operator or `=` on an empty display causes an error
