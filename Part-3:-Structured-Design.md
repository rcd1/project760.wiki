In this section, you will apply structured design principles
to your chosen system. Use the examples from lecture as models.
You must provide example code snippets using your favorite language.
The examples at the end of the slides are written in Java.    
[My favoritest reference powerpoint slides](https://github.com/user-attachments/files/35833062/ITEC760_Lecture4_Structured_Design.1.pptx)   


Principles to Cover:
***
1. Decomposition and Modularization: Dividing the system into many classes because it's nice 👍
#### Bad Design    
```
class LibrarySystemStupidAndBad {
    void authenticateUser() {/* ... */}
    void searchCatalog() {/* ... */}
    void checkoutBook() {/* ... */}
    void returnBook() {/* ... */}
    void registerPatron() {/* ... */}
    void deactivatePatron() {/* ... */}
}
```
> Way too many responsibilities!! We can have more than one class.
#### Better Design
```
class CatalogService {
    void searchCatalog() {/* ... */}
}

class CirculationService {
    void checkoutBook() {/* ... */}
    void returnBook() {/* ... *}
}

class AccountService {
    void registerPatron() {/* ... */}
    void deactivatePatron() {/* ... */}
}
/* and so forth and so on... */
```
> Dividing our system into modules makes each of them easier to understand and maintain!
It'll be faster to repair when we can tell exactly which module has failed, and it can help us hide the implementation from the other modules. Who knows why things may need to be updated or replaced...    
2. Coupling and Cohesion: How much do modules rely on each other, and how much inside of the modules is relevant to each other?    
#### Bad Design!
```
class AccountServiceBadAndNotVeryGood {
    void registerPatron(Patron patron) {
        // Register the patron
    }

    void deactivatePatron(int patronId) {
        // Deactivate the account
    }

    void writeAuditLog(String message) {
        // Open a log file and write to it
    }
}
```
> AccountService shouldn't have an auditlog function, it doesn't match the account-based functions it has.    
> If other modules want to log something, will they need to use AccountService or implement their own? Maintaining the auditing functions like this will take forever.   
> We can create an interface and then create classes that implement the interface in whatever way we need.
#### Betterer Design
```
interface AuditLogger {
    void writeAuditLog(String message);
}

class FileAuditLogger implements AuditLogger {
    public void writeAuditLog(String message) {
        // Write to a log file
    }
}

class AccountService {
    private final AuditLogger logger;

    AccountService(AuditLogger logger) {
        this.logger = logger;
    }

    void registerPatron(Patron patron) {
        // Register the patron
        logger.writeAuditLog("Patron registered!");
    }

    void deactivatePatron(int patronId) {
        // Deactivate the account
        logger.writeAuditLog("Patron deactivated ;-;");
    }
}
```
3. Abstraction: The separation of concerns between the developer and the user. Who needs to know the algorithms and who needs to know the buttons?    
#### Bad Design!!
```
class LibrarianInterface {
    void checkoutBook(int patronId, int copyId) {
        database.beginTransaction();
        database.insertLoan(patronId, copyId);
        database.updateCopyAvailability(copyId, false);
        database.commitTransaction();
    }
}
```
> Why should the librarian interface have to understand exactly how the database would handle its transactions? It just wants to checkout a book, give the database what it needs and let *it* deal with its own paperwork.    
#### Bettererer Design
```
class LibrarianInterface {
    void checkoutBook(int patronId, int copyId) {
        circulationService.checkoutBook(patronId, copyId);
    }
}
```
> See how much cleaner it is here? The interface will know about the CirculationService, and it's expected that the module handling circulation can handle checking out a book for a librarian. It is okay to delegate tasks and let others handle it however they choose to. Trust them!    
4. Separation of Interface and Implementation    
#### Bad Design!!!
```
class CatalogService {
    private MySQLCatalogStorage storage =
        new MySQLCatalogStorage();

    void addBook(Book book) {
        storage.saveBook(book);
    }

    Book findBook(int bookId) {
        return storage.getBook(bookId);
    }
}
```
> Forcing the storage to by MySQL, are ya? What if I wanted PostgreSQL instead, or if I needed to test the catalog without connecting to the database?    
#### Betterererer Design
```
interface CatalogStorage {
    void saveBook(Book book);
    Book getBook(int bookId);
}

class MySQLCatalogStorage implements CatalogStorage {
    public void saveBook(Book book) {
        // Store book in MySQL
    }

    public Book getBook(int bookId) {
        // Retrieve book from MySQL
        return null; // Placeholder
    }
}

class CatalogService {
    private final CatalogStorage storage;

    CatalogService(CatalogStorage storage) {
        this.storage = storage;
    }

    void addBook(Book book) {
        storage.saveBook(book);
    }

    Book findBook(int bookId) {
        return storage.getBook(bookId);
    }
}
```
> Now we can decide to use MySQL as the backend, or something else. We just need to reimplement the interface in another class and add the kind of storage we want in the constructor of the catalog service!     
5. Encapsulation and Information Hiding
#### Bad Design!!!!    
```
class BookCopy {
    public int copyId;
    public boolean available = true;
}

class CirculationService {
    void checkoutBook(BookCopy copy) {
        copy.available = false;
    }

    void returnBook(BookCopy copy) {
        copy.available = true;
    }
}
```
> Other classes can change the available boolean directly? Anyone can make that copy available then... what's the point of reserving it then? Give the BookCopy some control!
#### Bettererererer Design
```
class BookCopy {
    private final int copyId;
    private boolean available = true;

    BookCopy(int copyId) {
        this.copyId = copyId;
    }

    public int getCopyId() {
        return copyId;
    }

    public boolean isAvailable() {
        return available;
    }

    public void checkout() {
        if (!available) {
            throw new IllegalStateException(
                "Book is already checked out!"
            );
        }
        available = false;
    }

    public void returnBook() {
        if (available) {
            throw new IllegalStateException(
                "Book is not checked out!"
            );
        }
        available = true;
    }
}
```
> Now the BookCopy clearly defines when it is and isnt available (on checkout and on return). And now we can give accessors to other classes instead of them accessing the variables directly, otherwise they could modify the variable however they want. But out checkout and return methods will modify availability so that it follows the state of the BookCopy rather than the convenience of the other classes.      
6. Sufficiency, Completeness, and Primitiveness   
#### Bad Design!!!! 
```
class CatalogService {
    void addBookAndCopy(Book book, BookCopy copy) {
        // Create catalog entry
        // Register physical copy
    }

    void findBookAndRemoveCopy(int bookId, int copyId) {
        // Find catalog entry
        // Remove physical copy
    }
}
```
> Is this all the Catalog can do? What if a patron wants to find a book? or if a librarian wants to update an existing entry in the catalog? Why is it they are expected to find a book in the catalog *and also* remove a copy of it? Those are separate verbs... return to atomic instructions (but there are times to not get so granular, looking at you `malloc`...)
#### Betterererererer Design
```
class CatalogService {
    void addBook(Book book) {/* ... */}

    Book findBook(int bookId) {/* ... */}

    void updateBook(Book book) {/* ... */}

    void removeBook(int bookId) {/* ... */}

    void addCopy(int bookId, BookCopy copy) {/* ... */}

    void removeCopy(int copyId) {/* ... */}

    List<Book> searchCatalog(String query) {/* ... */}

    List<BookCopy> getCopies(int bookId) {/* ... */}
}
```
> Now the caller can create their own special procedures using some combination of the basic operations available to them in the CatalogService. 
   
For each of the 6 principles, submit:
- A "bad design" (example of what NOT to do)
- A "good design" (your improved approach)
- A short justification of why the good design follows the principle
