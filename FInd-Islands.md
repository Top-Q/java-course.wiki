# Find Islands in 2D array

Given a boolean 2D matrix, find the number of islands. A group of connected 1s forms an island. For example, the below matrix contains 5 islands

````
Input : mat[][] = {{1, 1, 0, 0, 0},
                   {0, 1, 0, 0, 1},
                   {1, 0, 0, 1, 1},
                   {0, 0, 0, 0, 0},
                   {1, 0, 1, 0, 1} 
Output : 5
````

````Java
package com;

public class FindIslands {

	private final static int SIZE = 5;

	private static int[][] map = new int[SIZE][SIZE];

	private static int islandCounter;
	
	
	public static void main(String[] args) {
		generateMap();
		printMap();
		
		// Your code comes here (You can, and should, add also methods)
		
		
		
		System.out.println("Number of islands: " + islandCounter);

	}

	static void printMap() {
		for (int x = 0; x < SIZE; x++) {
			for (int y = 0; y < SIZE; y++) {
				System.out.print(map[x][y] + " ");
			}
			System.out.println("");
		}

	}

	static void generateMap() {
		map[0] = new int[] { 1, 1, 0, 0, 0 };
		map[1] = new int[] { 0, 1, 0, 0, 1 };
		map[2] = new int[] { 1, 0, 0, 1, 1 };
		map[3] = new int[] { 0, 0, 0, 0, 0 };
		map[4] = new int[] { 1, 0, 1, 0, 1 };
	}


}

````