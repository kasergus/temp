## Specification analysis

### Key actors and use cases

* **Actors** - member, librarian and system
* **Use cases** - browse books, borrow book, return book, manage catalog and pay fines / membership fees

*Member* is actor because it is a client of our library, which has access to appropriate functionality. *Librarian* is actor because we need personal for adding, updating and removing books from catalog (librarians also need access to some functionality). *System* in that case is also actor, because it needs to verify book availability and create loan record when member borrows a book, also system needs to check for overdue fines and update availability when member returns a book.

P.S. Every use case was clearly declared in assignment's [System Use Cases](https://gitlab.lnu.se/jomaah/1dv607-assignments/-/blob/main/HT2025/library_lounge.md#system-use-cases) section.

## UML models

![class diagram](../diagrams/classPart2.svg)

### Entities

* **Member** - client of library, it can pay and return a book. Member can not borrow the book, because it don't have access to books, which it didn't borrow (instead system can provide functionality for member to borrow a book)

* **Book** - book has only availability attribute (it don't have title, cost, article, author, creation date, etc - because it is unnecessary information in the context of this assignment)

* **Librarian** - personal of the library. They maintain it, for example they are able to add, update and remove books from the catalog. Also they can process Fines for members if they broke rules (for example borrowed book for too long term or returned it damaged)

* **System** - in that case system do all automated functionality, which does not require human involvement. For example when member borrows a book - it can provide functionality for borrowing the book (for example display available books), verify book availability (in order to be sure that nobody have borrowed it before) and create loan record, when member returns a book - it can check for overdue fees and update book availability

* **PaymentService** - service for handle member payments for fees, fines and membership

* **Membership** - payment plan for members. It has a cost attribute, which members will pay monthly

### Relations

* **Member - Membership** - if member wants to create a payment plan, it can have a membership. There is situations when member want to pay once, without payment plans, that is why member can have zero membership (as well as membership can have zero members)

* **Member - Book** - if member borrowed book, it can access to it. Member can have many borrowed books, but book can not be borrowed by more than one member (but book can be borrowed by zero members)

* **Member - Librarian** - member can be managed by many librarians, for example one librarian will process fee for the member, and second librarian will write to member about fee. As well as librarian can manage multiple members.

* **Librarian - Book** - book can be managed by many librarians, for example one librarian can set this book as unavailable, then another librarian can set this book as available (when member will return it)

* **System - PaymentService** - system integrate only one payment service, while payment service can be integrated by only one system.

### Derivations

* **Book -> System** - system needs a book to validate the availability, provide functionality for borrowing it to the member, etc

* **PaymentService -> Member** - member needs a payment service in order to pay the membership fees or fines

P.S. Derivations are not relationships, so there is no limits like `0..*` or `0..1`, because system doesn't "owns" any books, as well as member doesn't "owns" payment service.
