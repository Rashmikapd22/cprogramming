# cprogramming
Got it — here’s a **clean, ready-to-copy single document** with **Introduction + Input + Output + Code for all 5 programs together** 👇

---

# 📄 **C Programming Assignment**

## **Introduction**

This document contains solutions to basic C programming problems using control structures like `if-else` and `switch`. The programs demonstrate logical thinking, conditional execution, and menu-driven operations without relying on advanced or built-in functions.

---

# **1. Maximum of Three Numbers (Without Logical Operators)**

## **Input**

Three integer numbers entered by the user.

## **Output**

Displays the maximum among the three numbers.

## **Code**

```c
#include <stdio.h>

int main() {
    int a, b, c, max;

    printf("Enter three numbers: ");
    scanf("%d %d %d", &a, &b, &c);

    max = a;

    if (b > max)
        max = b;

    if (c > max)
        max = c;

    printf("Maximum = %d", max);

    return 0;
}
```

## **Sample Output**

```
Enter three numbers: 10 25 15
Maximum = 25
```

---

# **2. Leap Year (Century / Non-Century)**

## **Input**

A year (integer).

## **Output**

Displays whether the year is:

* Century leap year
* Non-century leap year
* Not a leap year

## **Code**

```c
#include <stdio.h>

int main() {
    int year;

    printf("Enter year: ");
    scanf("%d", &year);

    if (year % 400 == 0) {
        printf("%d is a century leap year", year);
    }
    else if (year % 100 == 0) {
        printf("%d is not a leap year", year);
    }
    else if (year % 4 == 0) {
        printf("%d is a non-century leap year", year);
    }
    else {
        printf("%d is not a leap year", year);
    }

    return 0;
}
```

## **Sample Output**

```
Enter year: 2024
2024 is a non-century leap year
```

---

# **3. Character Type Checker**

## **Input**

A single character.

## **Output**

Displays whether the character is:

* Alphabet (and whether vowel/consonant)
* Digit
* Special character

## **Code**

```c
#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf("%c", &ch);

    if ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) {
        printf("Alphabet\n");

        if (ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u'||
            ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U')
            printf("Vowel");
        else
            printf("Consonant");
    }
    else if (ch >= '0' && ch <= '9') {
        printf("Digit");
    }
    else {
        printf("Special Character");
    }

    return 0;
}
```

## **Sample Output**

```
Enter a character: e
Alphabet
Vowel
```

---

# **4. ATM Simulation**

## **Input**

User selects menu options and enters amount for deposit/withdraw.

## **Output**

Performs operations:

* Check balance
* Deposit money
* Withdraw money
* Exit

## **Code**

```c
#include <stdio.h>

int main() {
    int choice;
    float balance = 1000, amount;

    do {
        printf("\n1.Check Balance\n2.Deposit\n3.Withdraw\n4.Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                printf("Balance = %.2f", balance);
                break;

            case 2:
                printf("Enter deposit amount: ");
                scanf("%f", &amount);
                balance += amount;
                break;

            case 3:
                printf("Enter withdraw amount: ");
                scanf("%f", &amount);
                if(amount <= balance)
                    balance -= amount;
                else
                    printf("Insufficient balance");
                break;

            case 4:
                printf("Exiting...");
                break;

            default:
                printf("Invalid choice");
        }

    } while(choice != 4);

    return 0;
}
```

## **Sample Output**

```
1.Check Balance
2.Deposit
3.Withdraw
4.Exit
Enter choice: 1
Balance = 1000.00
```

---

# **5. Menu Driven Calculator**

## **Input**

Two numbers and a choice of operation.

## **Output**

Performs arithmetic operation:

* Addition
* Subtraction
* Multiplication
* Division

## **Code**

```c
#include <stdio.h>

int main() {
    int choice;
    float a, b;

    printf("Enter two numbers: ");
    scanf("%f %f", &a, &b);

    printf("1.Add\n2.Subtract\n3.Multiply\n4.Divide\n");
    printf("Enter choice: ");
    scanf("%d", &choice);

    switch(choice) {
        case 1:
            printf("Result = %.2f", a + b);
            break;

        case 2:
            printf("Result = %.2f", a - b);
            break;

        case 3:
            printf("Result = %.2f", a * b);
            break;

        case 4:
            if (b != 0)
                printf("Result = %.2f", a / b);
            else
                printf("Division by zero error");
            break;

        default:
            printf("Invalid choice");
    }

    return 0;
}
```

## **Sample Output**

```
Enter two numbers: 10 5
Enter choice: 1
Result = 15.00
```

---




* Turn this into a **perfect formatted PDF (with cover page + borders)**
* Or give a **ready GitHub repo description + viva questions**
