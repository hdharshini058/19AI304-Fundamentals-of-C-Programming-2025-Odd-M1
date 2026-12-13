# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 07-09-2026
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main()
{
    // Integer literal
    printf("Integer literal   : %d\t Size: %zu bytes\n", 10, sizeof(10));

    // Float literal (3.14 is a double by default in C; 3.14f would be a float)
    printf("Float literal     : %f\t Size: %zu bytes\n", 3.14, sizeof(3.14));

    // Character literal (in C, 'A' is of type int)
    printf("Character literal : %c\t Size: %zu bytes\n", 'A', sizeof('A'));

    // String literal (size includes the '\0' null terminator)
    printf("String literal    : %s\t Size: %zu bytes\n", "Hello C", sizeof("Hello C"));

    return 0;
}
# Output:
<img width="1546" height="626" alt="Screenshot 2026-12-13 123728" src="https://github.com/user-attachments/assets/eb9c9084-dacd-4aef-942f-be21446da571" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 07-09-2026
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define PI 3.14159          // Macro constant

int main()
{
    const int DAYS = 7;     // Constant variable

    printf("Value of PI (macro constant)    : %f\n", PI);
    printf("Value of DAYS (constant variable): %d\n", DAYS);

    return 0;
}
# Output:
<img width="1428" height="606" alt="Screenshot 2026-12-13 124331" src="https://github.com/user-attachments/assets/aa9528f2-eeb8-4e2a-affc-cac0000c0da6" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 07-09-2026
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main()
{
    int a = 25;
    float b = 3.14f;
    double c = 2.718281828;
    char d = 'Z';

    printf("Integer (int)      : %d\n", a);
    printf("Float (float)      : %f\n", b);
    printf("Double (double)    : %lf\n", c);
    printf("Character (char)   : %c\n", d);

    return 0;
}
# Output:
<img width="1393" height="670" alt="Screenshot 2026-12-13 124727" src="https://github.com/user-attachments/assets/9f542453-7473-4993-98a3-76f643253deb" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 07-09-2026
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main()
{
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    // Arithmetic operations
    printf("\n--- Arithmetic Operations ---\n");
    printf("Sum        (a + b) = %d\n", a + b);
    printf("Difference (a - b) = %d\n", a - b);
    printf("Product    (a * b) = %d\n", a * b);

    if (b != 0)
    {
        printf("Quotient   (a / b) = %d\n", a / b);
        printf("Remainder  (a %% b) = %d\n", a % b);
    }
    else
    {
        printf("Division and remainder are not possible when b = 0\n");
    }

    // Bitwise operations
    printf("\n--- Bitwise Operations ---\n");
    printf("AND         (a & b)  = %d\n", a & b);
    printf("OR          (a | b)  = %d\n", a | b);
    printf("XOR         (a ^ b)  = %d\n", a ^ b);
    printf("Left shift  (a << b) = %d\n", a << b);
    printf("Right shift (a >> b) = %d\n", a >> b);
    printf("NOT of a    (~a)     = %d\n", ~a);
    printf("NOT of b    (~b)     = %d\n", ~b);

    return 0;
}
# Output:
<img width="1372" height="1086" alt="Ex4_program_and_output" src="https://github.com/user-attachments/assets/27b553d8-8e9a-4e54-a9b1-fafa9e66672b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 07-09-2026
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main()
{
    char ch;

    printf("Enter a character: ");
    scanf("%c", &ch);

    // Nested ternary operator
    (ch >= '0' && ch <= '9') ? printf("%c is a Digit\n", ch) :
    ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) ?
        ((ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
          ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U') ?
            printf("%c is a Vowel\n", ch) :
            printf("%c is a Consonant\n", ch)) :
        printf("%c is a Special Symbol\n", ch);

    return 0;
}
# Output:
<img width="1317" height="687" alt="Ex5_program_and_all_outputs" src="https://github.com/user-attachments/assets/548a8769-671c-47a3-86dc-1a70b142cf1a" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


