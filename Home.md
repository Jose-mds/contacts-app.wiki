
# Contacts App – Project Wiki

## Project Overview

This project is a contact management application developed using Python. It allows users to add, find, update, remove and search for contacts through a simple menu-driven interface.

The application was developed to demonstrate the use of data structures and algorithms, particularly hash maps, sorting algorithms and binary search.

## Main Features

- Add contacts with a name, phone number, email address and postal address.
- Find contacts using their names.
- Update existing contact details.
- Remove contacts from the contact book.
- Display contacts in alphabetical order.
- Search for contacts using the beginning of a name.
- Search using a full or partial phone number.
- Validate contact information and prevent duplicate names.

## Data Structures and Algorithms

The application uses a custom Hash Map with separate chaining to store and retrieve contacts.

It also includes:

- **Merge Sort:** Used to arrange contacts alphabetically.
- **Bubble Sort:** Implemented as an alternative sorting algorithm for comparison.
- **Binary Search (lower bound):** Used to find the starting position for name-prefix searches.

## Project Files

| File | Purpose |
|---|---|
| `main.py` | Runs the interactive application menu. |
| `contact.py` | Defines contacts and validates their details. |
| `hashmap.py` | Implements the custom Hash Map. |
| `sorting.py` | Contains the sorting and searching algorithms. |
| `contact_book.py` | Manages contact operations and searches. |
| `test_contacts.py` | Contains automated tests for the application. |

## Running the Application

Open a terminal in the project folder and run:

`python main.py`

To run the automated tests, use:

`python -m pytest -v`

## Wiki Contents

The other pages in this Wiki provide further information about the project's design decisions, algorithm performance, testing and development progress.
