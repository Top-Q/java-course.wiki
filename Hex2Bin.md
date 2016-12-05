# Hex2Bin

Write a program called **Hex2Bin** to convert a hexadecimal string into its equivalent binary string. 

For example, for string "17acf" or ""17ACF"" the output should be:

````
0001 0111 1010 1100 1111
````

Use an array as a lookup table

````Java
		String[] hexBits = {"0000", "0001", "0010", "0011",
			                "0100", "0101", "0110", "0111",
			                "1000", "1001", "1010", "1011",
			                "1100", "1101", "1110", "1111"};	
````

Try to do it with only two *if* clauses.

````Java
public class Hex2Bin {
	public static void main(String[] args) {

		// @formatter:off
		String[] hexBits = {"0000", "0001", "0010", "0011",
			                "0100", "0101", "0110", "0111",
			                "1000", "1001", "1010", "1011",
			                "1100", "1101", "1110", "1111"};		
		// @formatter:on

		String hex = "17Acf";

		for (int i = 0; i < hex.length(); i++) {
                 // Your code here

		}
	}
}
````
