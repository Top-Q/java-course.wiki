# Remove elements from list

Write a function that takes an input list and an interval n and returns a new list with all the elements of the original list, in order, except that every nth item has been removed. 

For example, for the list `[10, 20, 30, 40, 50, 60, 70, 80, 90]` and the interval `4`, the program will print `[10, 20, 30, 50, 60, 70, 90]`.

````Java
public class RemoveItemsFromList {

	public static List<Integer> removeNthElement(List<Integer> list, int interval) {
		List<Integer> response = new ArrayList<Integer>(list);
		// You code here
		return response;
	}

	public static void main(String[] args) {
		List<Integer> myList = new ArrayList<Integer>();
		for (int i = 10; i < 100; i += 10) {
			myList.add(i);
		}
		System.out.println("My list : " + myList);
		List<Integer> newList = removeNthElement(myList, 4);
		System.out.println("New list: " + newList);
	}

}

````

Output:
````
My list : [10, 20, 30, 40, 50, 60, 70, 80, 90]
New list: [10, 20, 30, 50, 60, 70, 90]
````