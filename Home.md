# Smart Library Management System (SLMS)

## Requirements

### Functional Requirements

1. The system should allow books to be added to the library system.
2. The system should allow all stored books to be displayed.
3. The system should allow a member to search for a book by title.
4. The system should allow a member to borrow a book if it is available.
5. The system should prevent borrowing if the book is already borrowed.
6. The system should allow a member to return a borrowed book.
7. The system should allow a member to reserve a book if it is currently borrowed.
8. The system should prevent a book from being reserved more than once at the same time.
9. The system should record which member borrowed a book.
10. The system should record which member reserved a book.
11. The system should allow a member to view their borrowed books.
12. The system should limit each member to borrowing a maximum of 5 books.
13. The system should automatically update the status of a book when it is borrowed.
14. The system should automatically update the status of a book when it is returned.
15. The system should provide a simple console menu for user interaction.

### Non-Functional Requirements

1. The system should be easy to use through a menu-driven console interface.
2. The system should be implemented using object-oriented programming in C++.
3. The system should demonstrate encapsulation through private data members and public member functions.
4. The system should demonstrate inheritance using a general `User` class and specialised child classes.
5. The system should demonstrate polymorphism through overridden member functions such as `showMenu()`.
6. The system should be maintainable by separating classes into header and source files.
7. The system should be reliable by rejecting invalid actions such as borrowing unavailable books.
8. The system should compile and run in Visual Studio Code using a standard C++ compiler.
9. The system is a partial implementation and stores data in memory only during program execution.

## Class diagram
<img width="1360" height="813" alt="image" src="https://github.com/user-attachments/assets/f9fe3deb-d0e0-4c27-b95e-cf34e53e9184" />

## Pseudocode

### User::login

FUNCTION login(inputPassword)
    IF inputPassword == password
        RETURN true
    ELSE
        RETURN false
END FUNCTION

### LibrarySystem::searchByTitle

FUNCTION searchByTitle(title)
    found <- false
    FOR each book in books
        IF book.title contains title
            display book details
            found <- true
        END IF
    END FOR

    IF found == false
        print "No books found."
    END IF
END FUNCTION

### LibrarySystem::borrowBook

FUNCTION borrowBook(memberId, bookId)
    book <- find book by ID
    member <- find member by ID

    IF book not found OR member not found
        RETURN false
    END IF

    IF member.borrowedBookIds.size >= borrowLimit
        print "Borrow limit reached."
        RETURN false
    END IF

    IF book.status != "Available"
        print "Book is not available."
        RETURN false
    END IF

    dueDate <- current date + 14 days
    success <- book.borrow(memberId, dueDate)

    IF success
        add bookId to member.borrowedBookIds
        print "Book borrowed successfully."
        RETURN true
    END IF

    RETURN false
END FUNCTION

