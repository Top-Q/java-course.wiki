# Print X on board

Write a program that prints a board of 5 characters on 5 characters. Use the character 'o' in each cell.

~~~~~
 o  o  o  o  o 
 o  o  o  o  o 
 o  o  o  o  o 
 o  o  o  o  o 
 o  o  o  o  o 
~~~~~


Change it to print the character 'x' as shown in the following diagram:

~~~~
 x  o  o  o  x 
 o  x  o  x  o 
 o  o  x  o  o 
 o  x  o  x  o 
 x  o  o  o  x 
~~~~

**Hint**

It is best to use nested loops. e.g.:
~~~~~ Java
		for (int x = 0; x < 5; x++) {
			for (int y = 0; y < 5; y++) {
			}
		}
~~~~~
