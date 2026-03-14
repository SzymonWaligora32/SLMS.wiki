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

```md
# Pseudocode

## Main Program

```text
START

    Create LibrarySystem object
    Create sample books
    Add sample books to system
    Create sample member
    Add sample member to system

    REPEAT
        Display main menu
        1. Show all books
        2. Search book by title
        3. Borrow book
        4. Return book
        5. Reserve book
        6. View borrowed books
        0. Exit

        Input user choice

        CASE choice OF

            1:
                Display all books

            2:
                Ask user for title
                Search books by title
                Display result

            3:
                Ask user for book ID
                Attempt to borrow selected book

            4:
                Ask user for book ID
                Attempt to return selected book

            5:
                Ask user for book ID
                Attempt to reserve selected book

            6:
                Display borrowed books for member

            0:
                Display exit message

            DEFAULT:
                Display invalid choice message

        END CASE

    UNTIL choice = 0

END
