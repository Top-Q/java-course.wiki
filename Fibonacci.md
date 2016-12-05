# Fibonacci

Write a program called Fibonacci to display the first 20 Fibonacci numbers F(n), where F(n)=F(n–1)+F(n–2) and F(1)=F(2)=1. Also compute their average. The output shall look like:

````
1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765
````

```` Java
public class Fibonacci {

	public static void main(String[] args) {
		int first = 1;
		int second = 1;
		System.out.print(first + " ");
		System.out.print(second + " ");
	}

}
````