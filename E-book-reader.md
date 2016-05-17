# E-book reader

Implement an e-book reader with the following entities:

### EBook
EBook has the following members:
* title
* author
* numOfPages
* currentPage

In addition, it has the following methods
* Forward - move one page forward
* Back - move one page backward
* All the appropriate getters and setters

### Mobi book
Mobi is one of the e-book available formats.

Object from type MobiBook, will have all the properties of an EBook but the Mobi format allows users to compress the book data, so the class that represents it should have an additional field from type boolean
* compressed

### Epub book
Epub is another e-book format. It has the ability to fix the layout width, so it should an additional int field
* fixedWidth


### EBookReader
The class represents the actual reader device (e.g. Kindle). The reader can keep maximum 100 books, no matter from what type (EPub or Mobi).
In addition, it should provide the following methods:
* Add book - This method will add another book (no matter what is the format), to the reader
* Get book by title - This method will receive a book title as parameter and will return the instance of the book with the same title. If no book was found with the given title, the method will return _null_


### MyEBookApplication
This is the class that should contain the _main_ method. Use it to test your classes.
Following you can find a suggested implementation:

~~~~ Java
	public static void main(String[] args) {
		EBookReader reader = new EBookReader();

		EpubBook epBook = new EpubBook("Harry Potter and the Cursed Child", "J.K Rolling", 312);
		epBook.setFixedWidth(28);
		reader.addBook(epBook);

		epBook = new EpubBook("When Breath Becomes Air", "Paul Kalanithi", 390);
		reader.addBook(epBook);

		MobiBook mBook = new MobiBook("To Kill a Mockingbird", "Harper Lee", 213);
		reader.addBook(mBook);

		mBook = new MobiBook("Me Before You", "Jojo Moyes", 142);
		mBook.setCompressed(true);
		reader.addBook(mBook);

		EBook book = reader.getBookByTitle("To Kill a Mockingbird");
		System.out.println("Author of '" + book.getTitle() + "' is: " + book.getAuthor());

		book.forward();
		book.forward();
		System.out.println("Current page: " + book.getCurrentPage());

		book.back();
		System.out.println("Current page: " + book.getCurrentPage());
	}

~~~~

The output should be:

~~~~
Author of 'To Kill a Mockingbird' is: Harper Lee
Current page: 2
Current page: 1
~~~~