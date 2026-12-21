# C-programming-practice
 A collection of basic C programs and logic exercises for practice.

c-programming-practice/
├── README.md
└── simple_calculator.c



#include <stdio.h>

int main() {
    char operator;
    double num1, num2;

    printf("Enter an operator (+, -, *, /): ");
    scanf(" %c", &operator);

    printf("Enter two numbers: ");
    scanf("%lf %lf", &num1, &num2);

    switch (operator) {
        case '+':
            printf("%.2lf + %.2lf = %.2lf\n", num1, num2, num1 + num2);
            break;
        case '-':
            printf("%.2lf - %.2lf = %.2lf\n", num1, num2, num1 - num2);
            break;
        case '*':
            printf("%.2lf * %.2lf = %.2lf\n", num1, num2, num1 * num2);
            break;
        case '/':
            if (num2 != 0)
                printf("%.2lf / %.2lf = %.2lf\n", num1, num2, num1 / num2);
            else
                printf("Error: Division by zero.\n");
            break;
        default:
            printf("Error: Invalid operator.\n");
    }

    return 0;
}


# C Programming Practice

This repository contains beginner-friendly C programs written while practicing core programming concepts like loops, conditionals, and functions.

## Included Programs
- `simple_calculator.c`: A command-line calculator supporting basic arithmetic operations.

## How to Run
Compile the code using GCC and run the executable:
```bash
gcc simple_calculator.c -o calculator
./calculator

