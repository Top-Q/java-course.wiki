# Simple Calculator

Write a program that receives from the user two numbers and a number that represents one of the four arithmetic operations (+,-,*,/), calculates and prints the result. 

Example for the application output:

~~~~~
Please enter the first number:
4
Please enter the second number:
5
Please select operation. 1 for +, 2 for -, 3 for * and 4 for /:
1
Result: 9
~~~~~

For this exercise you may need to use Java scanner if you will want to create an interactive application. 

Here is a usage example that will allow you to read inputs from the user:

````java
import java.util.Scanner;
````

~~~~~ Java



Scanner scanner = new Scanner(System.in);
System.out.println("Please write something");
String s = scanner.nextLine();
System.out.println("This is what you wrote: " + s);

// Closing the scanner
scanner.close();

~~~~~

To parse the integer value from a string use:

~~~~~ Java

int numValue = Integer.parseInt("12");
~~~~~~