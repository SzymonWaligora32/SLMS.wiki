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

### Main Program

```text
START

    Create LibrarySystem
    Add sample books
    Add sample member

    REPEAT
        Display menu

        1 Show all books
        2 Search book by title
        3 Borrow book
        4 Return book
        5 Reserve book
        6 View borrowed books
        0 Exit

        Input user choice

        IF choice = 1
            Display all books

        ELSE IF choice = 2
            Ask user for title
            Search book by title

        ELSE IF choice = 3
            Ask user for book ID
            Borrow book

        ELSE IF choice = 4
            Ask user for book ID
            Return book

        ELSE IF choice = 5
            Ask user for book ID
            Reserve book

        ELSE IF choice = 6
            Display borrowed books

        ELSE IF choice = 0
            Exit program

        ELSE
            Display "Invalid choice"

    UNTIL user exits program

END
```

### Borrow Book

```text
FUNCTION borrowBook(memberId, bookId)

    Find member
    Find book

    IF member not found OR book not found
        RETURN false
    END IF

    IF member already borrowed 5 books
        DISPLAY "Borrow limit reached"
        RETURN false
    END IF

    IF book status is not Available
        DISPLAY "Book is not available"
        RETURN false
    END IF

    set book status to Borrowed
    set borrowedBy to memberId
    add book to member borrowed list

    DISPLAY "Book borrowed successfully"

    RETURN true

END FUNCTION
```

### Return Book

```text
FUNCTION returnBook(memberId, bookId)

    Find member
    Find book

    IF member not found OR book not found
        RETURN false
    END IF

    IF member did not borrow book
        DISPLAY "Invalid return"
        RETURN false
    END IF

    set book status to Available
    set borrowedBy to -1
    remove book from member borrowed list

    DISPLAY "Book returned successfully"

    RETURN true

END FUNCTION
```

### Reserve Book

```text
FUNCTION reserveBook(memberId, bookId)

    Find member
    Find book

    IF member not found OR book not found
        RETURN false
    END IF

    IF book status is not Borrowed
        DISPLAY "Only borrowed books can be reserved"
        RETURN false
    END IF

    IF book already reserved
        DISPLAY "Book already reserved"
        RETURN false
    END IF

    set reservedBy to memberId

    DISPLAY "Book reserved successfully"

    RETURN true

END FUNCTION
```

## Test Strategy

| ID | Test Case | Input(s) | Expected Output | Actual Output | Action |
|----|-----------|----------|-----------------|---------------|--------|
| T01 | Display all books at startup | Menu option `1` | All stored books are displayed with ID, title, author, and status | All books displayed correctly | Pass |
| T02 | Search for an existing book by exact title | Menu option `2`, title `Clean Code` | Matching book is displayed | Matching book displayed correctly | Pass |
| T03 | Search for a book that does not exist | Menu option `2`, title `Unknown Book` | System displays `Book not found.` | Message displayed correctly | Pass |
| T04 | Borrow an available book | Menu option `3`, book ID `101` | System displays success message and book status changes to `Borrowed` | Borrow succeeded and status updated | Pass |
| T05 | View borrowed books after successful borrowing | Menu option `6` after borrowing book `101` | Borrowed book ID `101` appears in member borrowed list | Borrowed book list updated correctly | Pass |
| T06 | Return a borrowed book | Menu option `4`, book ID `101` | System displays success message and book status changes to `Available` | Return succeeded and status updated | Pass |
| T07 | View borrowed books after returning all books | Menu option `6` after returning borrowed book | System displays `No borrowed books.` | Message displayed correctly | Pass |
| T08 | Try to borrow a book that is already borrowed | Borrow book `101`, then attempt to borrow `101` again | System displays `Book is not available.` | Invalid borrow rejected correctly | Pass |
| T09 | Reserve a borrowed book | Borrow book `101`, then menu option `5`, book ID `101` | System displays `Book reserved successfully.` | Reservation accepted correctly | Pass |
| T10 | Try to reserve a book that is available | Menu option `5`, book ID for an available book such as `102` | System displays `Only borrowed books can be reserved.` | Invalid reservation rejected correctly | Pass |
| T11 | Try to reserve a book that has already been reserved | Borrow book `101`, reserve `101`, then reserve `101` again | System displays `Book already reserved.` | Second reservation rejected correctly | Pass |
| T12 | Borrow limit boundary test | Borrow 5 different books for the same member, then attempt a 6th borrow | System displays `Borrow limit reached (5 books).` | Borrowing beyond limit rejected correctly | Pass |
| T13 | Return a book that the member did not borrow | Attempt to return a book not borrowed by the logged member | System displays `This member did not borrow that book.` | Invalid return rejected correctly | Pass |
| T14 | Enter an invalid menu option | Menu option such as `9` | System displays `Invalid choice.` | Invalid menu input handled correctly | Pass |
| T15 | Exit the program | Menu option `0` | System displays exit message and program ends | Program exited correctly | Pass |


# Class Diagram

```mermaid
classDiagram
    class User {
        #int userId
        #string name
        #string password
        +User()
        +User(int id, string n, string p)
        +getUserId()
        +getName()
        +login(inputPassword)
        +showMenu()
    }

    class Member {
        -vector~int~ borrowedBooks
        +Member()
        +Member(int id, string n, string p)
        +addBorrowedBook(bookId)
        +removeBorrowedBook(bookId)
        +viewBorrowedBooks()
        +getBorrowedBooks()
        +showMenu()
    }

    class Librarian {
        +Librarian()
        +Librarian(int id, string n, string p)
        +showMenu()
    }

    class Administrator {
        +Administrator()
        +Administrator(int id, string n, string p)
        +showMenu()
    }

    class Book {
        -int bookId
        -string title
        -string author
        -string status
        -int borrowedBy
        -int reservedBy
        +Book()
        +Book(int id, string t, string a)
        +getBookId()
        +getTitle()
        +getAuthor()
        +getStatus()
        +getBorrowedBy()
        +getReservedBy()
        +setStatus(newStatus)
        +setBorrowedBy(memberId)
        +setReservedBy(memberId)
        +display()
    }

    class LibrarySystem {
        -vector~Book~ books
        -vector~Member~ members
        +addBook(book)
        +addMember(member)
        +showAllBooks()
        +searchByTitle(title)
        +borrowBook(memberId, bookId)
        +returnBook(memberId, bookId)
        +reserveBook(memberId, bookId)
        +findBookById(bookId)
        +findMemberById(memberId)
    }

    User <|-- Member
    User <|-- Librarian
    User <|-- Administrator
    LibrarySystem o-- Book
    LibrarySystem o-- Member