# Guessing Game

Write a guessing game where the user has to guess a secret number. After every guess the program tells the user whether their number was too large or too small. At the end the number of tries needed should be printed. I counts only as one try if they input the same number multiple times consecutively.




**Reading input from the user**

````Java
		Scanner scanner = new Scanner(System.in);
		System.out.println("Write you guess");
		String s = scanner.nextLine();
		System.out.println("Your guess is: " + s);

		// Closing the scanner
		scanner.close();

````