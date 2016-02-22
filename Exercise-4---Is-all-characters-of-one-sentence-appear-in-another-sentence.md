# Is all characters of one sentence appear in another sentence

You are given two strings that represents two sentences. Write a program that checks if all the characters that exists in the shorter sentence exists in the longer one.

Print a proper message for each one of the cases.

For example, if the long sentence is "The weather is awesome today" and the short sentence is "do it", the result should be that all characters are included. but if the shorter sentence is "Such a buzz", the result should be that the characters are not included.
 
~~~~~ Java
public class FindCharactersInSentence {

	public static void main(String[] args) {
		String longSentence = "The weather is awesome today";
		String shortSentence = "do it";

		boolean found = false;
		for (char c0 : shortSentence.toCharArray()) {
			for (char c1 : longSentence.toCharArray()) {
				found = false;
				if (c0 == c1) {
					found = true;
					break;
				}
			}
			if (!found) {
				break;
			}
		}
		if (found) {
			System.out.println("All the sentence '" + shortSentence + "' characters are found in the sentence '"
					+ longSentence + "'");
		} else {
			System.out.println("Not all the sentence '" + shortSentence + "' characters are found in the sentence '"
					+ longSentence + "'");

		}

	}
~~~~~