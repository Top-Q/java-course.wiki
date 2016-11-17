# Guessing Game

Write a guessing game where the user has to guess a secret number. After every guess the program tells the user whether their number was too large or too small. At the end the number of tries needed should be printed. I counts only as one try if they input the same number multiple times consecutively.




**Reading input from the user**

````Java
package com;

import java.util.Scanner;

public class GuessingGame {
	
	public static void main(String[] args) {
		int secretNum = 1 + (int)(Math.random() * 10);
		Scanner scanner = new Scanner(System.in);
		System.out.println("Write you guess");
		String input = scanner.nextLine();

		
		// You code
		
		
		// Closing the scanner
		scanner.close();
	}
	
}

````