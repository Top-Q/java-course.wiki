# Simple BF interpreter

Write a BF programming language interpreter. The language consists of only eight simple commands and an instruction pointer, but it is fully Turing-complete.


````
Character	Meaning
>	increment the data pointer (to point to the next cell to the right).
<	decrement the data pointer (to point to the next cell to the left).
+	increment (increase by one) the byte at the data pointer.
-	decrement (decrease by one) the byte at the data pointer.
.	output the byte at the data pointer.
,	accept one byte of input, storing its value in the byte at the data pointer.
[	if the byte at the data pointer is zero, then instead of moving the instruction pointer forward to the next command, jump it forward to the command after the matching ] command.
]	if the byte at the data pointer is nonzero, then instead of moving the instruction pointer forward to the next command, jump it back to the command after the matching [ command.
````

To keep our implementation simple, we will allow ourself a certain exemptions
* The program data will consist only 100 cells
* The interpreter will not support nested loops


For more information on the language refer to the [Wikipedia page](https://en.wikipedia.org/wiki/Brainfuck).

**Template:**

```` Java
public class BF {

    public static void execute(String input) throws Exception {
        char[] program = input.toCharArray();
        int[] data = new int[100];
        int dataPointer = 0;
        int label = 0;
        for (int instructionPointer = 0; instructionPointer < program.length; instructionPointer++) {
        	switch (program[instructionPointer]) {
        	case '>':
        		dataPointer++;
        		break;
        	}
        }
    }

    public static void main(String[] args) throws Exception{
        BF.execute("++++++++++[>+++++++>++++++++++>+++>+<<<<-]>++.>+.+++++++..+++.>++.<<+++++++++++++++.>.+++.------.--------.>+.>.");
    }
}

````


**Tips:**

Read input from the user:
````Java
int input = System.in.read();
````

Write output to console
```` Java
System.out.print((char)data[dataPointer]); //A
````
