# Remove duplicate elements from list

Write a function that takes an input list and returns a new list with all the elements of the original list, in order, except that in the case of duplicate elements all of the duplicates except the first has been removed.

For example, for list `[10, 10, 20, 30, 40, 50, 60, 70, 80, 90, 10, 20, 30, 40, 50, 60, 70, 80, 90]`, the result would be `[10, 20, 30, 40, 50, 60, 70, 80, 90]`

````Java
public class RemoveDuplicationsFromList {

	public static List<Integer> removeDups(List<Integer> list) {
		List<Integer> response = new ArrayList<Integer>();
		// Your code here
		return response;
	}

	public static void main(String[] args) {
		List<Integer> myList = new ArrayList<Integer>();
		for (int i = 10; i < 100; i += 10) {
			myList.add(i);
		}
		for (int i = 10; i < 100; i += 10) {
			myList.add(i);
		}

		System.out.println("My list : " + myList);
		List<Integer> newList = removeDups(myList);
		System.out.println("New list: " + newList);

	}

}
````

Output:

````
My list : [10, 10, 20, 30, 40, 50, 60, 70, 80, 90, 10, 20, 30, 40, 50, 60, 70, 80, 90]
New list: [10, 20, 30, 40, 50, 60, 70, 80, 90]

````