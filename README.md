Library Management System

A simple Python-based Library Management System that allows users to manage books, members, and borrowing operations using fundamental Python data structures.

Project Structure


library_management_system/
│
library.py          # Main implementation with all core functions
demo.py             # Demonstration script showing system usage
test_library.py     # Test cases using assert statements
uml_diagram.png     # Hand-drawn UML diagram (image file)
design_rationale.md # Design decisions documentation (1-2 pages)
README.md           # This file


Features

Core Data Structures

Books: Dictionary with ISBN as key and book details (title, author, genre, total copies) as value
Members: List of dictionaries containing member information (ID, name, email, borrowed books)
Genres: Tuple of valid book genres (Fiction, Non-Fiction, Sci-Fi, etc.)

Core Functions

Book Management

· add_book() - Add new books with unique ISBN and valid genre
· search_books() - Search books by title or author
· update_book() - Modify book details
· delete_book() - Remove books (only if not borrowed)

Member Management

· add_member() - Register new members with unique ID
· update_member() - Update member information
· delete_member() - Remove members (only if no borrowed books)

Borrowing System

· borrow_book() - Members can borrow up to 3 books if available
· return_book() - Return borrowed books

Installation & Usage

1. Clone or download the project files
2. Run the demonstration script:
   bash
   python demo.py
   
3. Execute tests to verify functionality:
   bash
   python test_library.py
   
4. Import and use in your own code:
   python
   from library import *
   

Documentation

UML Diagram

The hand-drawn UML diagram (uml_diagram.png) illustrates:

· Data structures and their relationships
· Function signatures and parameters
· System workflow and interactions

Design Rationale

The design_rationale.md document explains:

· Why dictionaries were chosen for books (ISBN-based quick lookup)
· Why lists were suitable for members (sequential processing)
· Why tuples work well for genres (immutable valid options)
· Trade-offs and alternative approaches considered

Testing

The system includes comprehensive tests covering:

1. Adding new books with validations
2. Member registration and borrowing limits
3. Book availability checks
4. Edge cases (borrowing when no copies available)
5. Data integrity during updates and deletions

Run tests with: python test_library.py

Example Usage

python
# Add a new book
add_book("978-0451524935", "1984", "George Orwell", "Fiction", 5)

# Register a member
add_member("M001", "John Doe", "john@email.com")

# Borrow a book
borrow_book("M001", "978-0451524935")

# Search for books
results = search_books("Orwell")


Requirements

· Python 3.6+
· No external dependencies
