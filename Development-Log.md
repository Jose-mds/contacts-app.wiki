
# Development Log

## 1. Project Setup

The project was started by creating a GitHub repository called `contacts-app`.

The repository was cloned onto the local computer and opened in Visual Studio Code. The initial project structure was created using separate Python files for the different parts of the application.

## 2. Contact Class

The Contact class was created in `contact.py`.

It stores the details of each contact, including:

- Name
- Phone number
- Email address
- Postal address

Validation was added to prevent empty names and invalid phone numbers.

## 3. Custom Hash Map

A custom Hash Map was implemented in `hashmap.py`.

Separate chaining was used to handle collisions. The Hash Map also includes automatic resizing when the load factor becomes greater than 0.75.

Tests were added to check inserting, retrieving, updating and removing entries, as well as resizing.

## 4. Sorting and Searching Algorithms

The algorithms were implemented in `sorting.py`.

These included:

- Merge Sort for efficient sorting.
- Bubble Sort as an alternative sorting algorithm.
- Binary Search through the `lower_bound` function.

The algorithms were tested using example lists to check that they returned the expected results.

## 5. Contact Book

The `ContactBook` class was developed in `contact_book.py`.

It connects the Contact class and Hash Map to provide the main contact management functions.

Features include adding, finding, updating and removing contacts, displaying contacts alphabetically and searching by name prefix or phone number.

A sorted cache was also introduced to avoid repeatedly sorting the contacts when the list had not changed.

## 6. Interactive Menu

The interactive menu was created in `main.py`.

Users can select different options to manage their contacts through the terminal. Error handling was also added to display messages when invalid information is entered.

Manual testing was carried out to check the main menu functions.

## 7. Testing and Fixes

Automated tests were developed using pytest in `test_contacts.py`.

During testing, a problem was identified with phone number validation because letters were initially being accepted.

The validation code was corrected to reject invalid phone numbers. The tests were run again to check the fix.

The latest test run completed successfully with 15 passing tests.

## 8. Documentation

The README file was created to explain the project, its features, files and instructions for running the application.

A GitHub Wiki was also created to provide more detailed documentation covering:

- Project overview.
- Design decisions.
- Big O analysis.
- Test plan and results.
- Development progress.

## 9. Current Project Status

The application currently supports its main contact management features.

The custom Hash Map, sorting algorithms, searching functions, interactive menu and automated tests have been implemented.

The latest automated test result was 15 passed.

The application currently stores contacts in memory while it is running, rather than saving them permanently to a database or file.


## Performance Testing and Final Documentation

- Created `performance_test.py` to compare Merge Sort and Bubble Sort.
- Tested both algorithms using datasets of 100, 500, 1,000, 2,000 and 4,000 items.
- Ran each algorithm three times for each dataset size and calculated the average execution time.
- Found that Merge Sort was significantly faster than Bubble Sort as the dataset size increased.
- Committed and pushed the performance testing file to GitHub.
- Added the practical performance results and analysis to the Big O Analysis and Test Plan and Results Wiki pages.

### Outcome

The performance comparison provided practical evidence supporting the theoretical time complexities of both sorting algorithms.
