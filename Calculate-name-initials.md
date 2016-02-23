# Calculate name Initials

Write a program that receives your first name and last name and prints your initials.

Notice that this application should work on any name and not only on yours...

For example, for input _"Itai Agmon"_ print _"IA"_

~~~~ Java
public class CalculateInitials {

	public static void main(String[] args) {
		// Do it using capital letters
		String name = "David Ben Gurion";
		StringBuilder initials = new StringBuilder();
		
        // Your code here 
        System.out.println("Initials" + initials); //DBG
		
	}

}
~~~~
**Hint:**
You can use:

~~~~ Java
Character.isUpperCase(char c);
~~~~