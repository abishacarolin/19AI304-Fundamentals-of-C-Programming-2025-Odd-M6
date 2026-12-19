# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 25-11-2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

void display(int n)
{
    static float value = 1.0f;

    value += 100.0f + n * 0.25f;

    printf("%.2f", value);
}

int main()
{
    int n, i;

    scanf("%d", &n);

    for (i = 0; i < 5; i++)
    {
        if (i > 0)
            printf("  ");

        display(n);
    }

    printf("\n");

    return 0;
}
# Output:
<img width="1496" height="711" alt="image" src="https://github.com/user-attachments/assets/6657543a-64a4-4b51-aa92-77c99aa6380b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 25-11-2026
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

int add(int a, int b)
{
    return a + b;
}

int subtract(int a, int b)
{
    return a - b;
}

int multiply(int a, int b)
{
    return a * b;
}

int divide(int a, int b)
{
    return a / b;
}

int main()
{
    int a, b, choice, result;
    int (*fp)(int, int);

    scanf("%d %d", &a, &b);

    printf("1. Addition\n");
    printf("2. Subtraction\n");
    printf("3. Multiplication\n");
    printf("4. Division\n");

    scanf("%d", &choice);

    switch (choice)
    {
        case 1:
            fp = add;
            break;

        case 2:
            fp = subtract;
            break;

        case 3:
            fp = multiply;
            break;

        case 4:
            if (b == 0)
            {
                printf("Division by zero is not allowed\n");
                return 0;
            }
            fp = divide;
            break;

        default:
            printf("Invalid Choice\n");
            return 0;
    }

    result = fp(a, b);
    printf("Result = %d\n", result);

    return 0;
}
# Output:
<img width="1310" height="793" alt="image" src="https://github.com/user-attachments/assets/be3e8b68-b5de-4b5c-b727-baed14fc2f5f" />

<img width="1400" height="785" alt="image" src="https://github.com/user-attachments/assets/783a5ce9-81e1-4979-bf49-36c31e66a006" />


# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 25-11-2026
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>

struct Employee
{
    int empNo;
    char name[50];
    float salary;
};

int main()
{
    struct Employee emp[100];
    int n, i;
    float maxSalary;

    scanf("%d", &n);

    if (n <= 0 || n > 100)
        return 0;

    for (i = 0; i < n; i++)
    {
        scanf("%d", &emp[i].empNo);
        scanf(" %49[^\n]", emp[i].name);
        scanf("%f", &emp[i].salary);
    }

    maxSalary = emp[0].salary;

    for (i = 1; i < n; i++)
    {
        if (emp[i].salary > maxSalary)
            maxSalary = emp[i].salary;
    }

    printf("Employee(s) with highest salary:\n");

    for (i = 0; i < n; i++)
    {
        if (emp[i].salary == maxSalary)
        {
            printf("Employee Number: %d\n", emp[i].empNo);
            printf("Name: %s\n", emp[i].name);
            printf("Salary: %.2f\n", emp[i].salary);
        }
    }

    return 0;
}
# Output:
<img width="1596" height="788" alt="image" src="https://github.com/user-attachments/assets/6742fe50-e4f6-4903-8c97-3957868560e9" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 25-11-2026
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>
#include <time.h>

struct Date
{
    int day;
    int month;
    int year;
};

int calculateAge(struct Date *dob)
{
    time_t t = time(NULL);
    struct tm *today = localtime(&t);
    int age;

    age = (today->tm_year + 1900) - dob->year;

    if ((today->tm_mon + 1) < dob->month ||
        ((today->tm_mon + 1) == dob->month &&
         today->tm_mday < dob->day))
    {
        age--;
    }

    return age;
}

int main()
{
    struct Date dob;
    int age;

    scanf("%d/%d/%d", &dob.day, &dob.month, &dob.year);

    age = calculateAge(&dob);

    printf("Present Age: %d years\n", age);

    return 0;
}
# Output:
<img width="1412" height="716" alt="image" src="https://github.com/user-attachments/assets/e9516a61-01cd-4843-a9d3-928bea63a65b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 25-11-2026
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union Data
{
    int num;
    char ch;
};

int main()
{
    union Data d;
    union Data *ptr = &d;

    ptr->num = 65;

    printf("Integer value: %d\n", ptr->num);
    printf("Character value: %c\n", (char)ptr->num);

    return 0;
}
# Output:
<img width="1331" height="506" alt="image" src="https://github.com/user-attachments/assets/c7459cb4-ce4e-46ac-b8db-6400355fa56b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


