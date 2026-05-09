

Library Management System using C++ OOp

que1: https://onlinegdb.com/kD6Cpj8AQ

Introduction

This project is a simple Library Management System developed in C++ using Object-Oriented Programming (OOP) concepts.

The system allows users to:

Add Books
Add DVDs
Display all library items
Search items by title
Check out items
Return items

The project also demonstrates:

Inheritance
Abstraction
Polymorphism
Encapsulation
Virtual Functions
Exception Handling
Features
Book Management
Add new books
Store title, author, ISBN, and due date
Check out and return books
DVD Management
Add new DVDs
Store title, director, duration, and due date
Check out and return DVDs
Search Functionality
Search any item by title
Display Functionality
Display all library items with details
Exception Handling
Handles invalid ISBN
Handles invalid duration
Handles invalid item index
OOP Concepts Used
Concept	Description
Class & Object	Used to create library items
Inheritance	Book and DVD inherit from LibraryItem
Encapsulation	Data members are private
Abstraction	Pure virtual functions used
Polymorphism	Base class pointer used for derived objects
Virtual Functions	Runtime polymorphism implementation
Exception Handling	try, catch, throw used
Classes Used
1. LibraryItem (Abstract Base Class)
Data Members
title
author
dueDate
Functions
checkOut()
returnItem()
displayDetails()
2. Book Class
Extra Data Members
isbn
isCheckedOut
Functions
Check out book
Return book
Display book details
3. DVD Class
Extra Data Members
duration
isCheckedOut
Functions
Check out DVD
Return DVD
Display DVD details
Technologies Used
C++
OOP Concepts
Exception Handling
Console-based Interface
How to Run the Program
Step 1:

Open any C++ compiler such as:

Dev C++
VS Code
CodeBlocks
Step 2:

Copy the source code into a .cpp file.

Example:

library.cpp
Step 3:

Compile the program.

Step 4:

Run the executable file.

Sample Menu
====== Library Management System ======

1. Add Book
2. Add DVD
3. Display All Items
4. Search Item by Title
5. Check Out Item
6. Return Item
7. Exit
Example Output
Enter Title: C++ Programming
Enter Author: Bjarne Stroustrup
Enter Due Date: 20-05-2026
Enter ISBN: 12345

Book added successfully!
Advantages of Project
Easy to understand
Demonstrates core OOP concepts
Beginner-friendly project
Simple user interface
Good for college practicals and viva
Future Improvements
File handling for data storage
Login system for librarian
Fine calculation for late returns
GUI version using C++ graphics
Database connectivity
Author

Disha Mehta
B.Sc. Data Science and Analytics

Conclusion

This Library Management System is a beginner-level C++ project that helps in understanding Object-Oriented Programming concepts practically. It provides a simple way to manage books and DVDs in a library using inheritance, abstraction, polymorphism, and exception handling.

I prefer this response
