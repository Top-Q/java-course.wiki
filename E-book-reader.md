# E-book reader

Implement an e-book reader with the following entities:

### Book
Book has the following members:
* title
* author
* numOfPages
* currentPage

In addition, it has the following methods
* Forward - move one page forward
* Back - move one page backward
* All the appropriate getters and setters

### Mobi book
Mobi is one of the e-book available formats. The Mobi format allows users to compress the book data, so the class that represents it should have an additional field from type boolean
* compressed

### Epub book
Epub is another e-book format. It has the ability to fix the layout width, so it should an additional int field
* fixedWidth


~~~~Java
public class EpubBook extends EBook {

	private int fixedWidth;
	
	public EpubBook(String title, String author, int numOfPages) {
		super(title, author, numOfPages);
	}

	public int getFixedWidth() {
		return fixedWidth;
	}

	public void setFixedWidth(int fixedWidth) {
		this.fixedWidth = fixedWidth;
	}
	
	

}
~~~~

### EBookReader
The class represents the actual reader. The reader can keep 10 books, no matter from what type.
In addition, it should provide the following methods:
* Add book - This method will add another book (no matter what is the format), to the reader
* Get book by title - This method will receive a book title as parameter and will return the instance of the book with the same title. If no book was found with the given title, the method will return _null_


### MyEBookApplication
This is the class that should contain the _main_ method. Use it to test you classes, add a 