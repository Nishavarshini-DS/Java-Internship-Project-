# Smart Library & book circulation management system 

A menu-driven Java console application for managing books, library members, and book issue/return activities.

## Features

- Add books with unique book IDs
- Display all books and their availability
- Search for books by title
- Register library members with unique member IDs
- Issue available books to registered members
- Return issued books
- Calculate overdue days and fines
- Display currently issued books

## Technologies Used

- Java
- Java Collections Framework (`ArrayList`)
- Java Date and Time API (`LocalDate`, `ChronoUnit`)

## Requirements

- Java Development Kit (JDK) 8 or later
- A terminal or command prompt

## How to Run

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Compile the program:

   ```bash
   javac Main.java
   ```

4. Run the program:

   ```bash
   java Main
   ```

## Fine Calculation

- Loan period: 14 days
- Fine: Rs. 2 per overdue day

## Project Structure

```text
Smart-Library-Management-System/
├── Main.java
├── README.md
└── .gitignore
```

## Note

This is a console-based project. Book, member, and issue-record data are stored in memory and are reset when the program exits.
