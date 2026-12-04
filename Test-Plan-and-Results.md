
# Test Plan and Results

## 1. Introduction

Testing was carried out to check that the Contacts App works correctly and that its data structures and algorithms produce the expected results.

Automated tests were written using pytest. These tests check individual parts of the application, including the Hash Map, Contact class and ContactBook.

Manual testing was also carried out using the interactive menu in `main.py`.

## 2. Hash Map Tests

The Hash Map tests check that the custom data structure can store, retrieve, update and remove information correctly.

| Test | What it checks | Expected result |
|---|---|---|
| Put and get | Stores a value and retrieves it using its key. | The correct value is returned. |
| Update existing contact | Replaces the value for an existing key. | The updated value is returned without increasing the size. |
| Remove contact | Removes an existing key. | Returns True and reduces the size. |
| Remove missing contact | Attempts to remove a key that does not exist. | Returns False. |
| Hash Map resizing | Adds enough entries to exceed the load factor limit. | Capacity increases from 8 to 16. |

## 3. Contact Validation Tests

These tests check that contact details are validated before they are accepted.

| Test | What it checks | Expected result |
|---|---|---|
| Create contact | Creates a contact with valid details. | Contact details are stored correctly. |
| Reject empty name | Attempts to create a contact without a name. | A ValueError is raised. |
| Reject invalid phone | Attempts to create a contact with letters in the phone number. | A ValueError is raised. |

## 4. Contact Book Tests

These tests check that the main contact management functions work correctly.

| Test | What it checks | Expected result |
|---|---|---|
| Add and find contact | Adds a contact and searches for it. | The correct contact is returned. |
| Reject duplicate name | Attempts to add another contact with the same name. | A ValueError is raised. |
| Update contact | Changes an existing contact's phone number. | The new phone number is stored. |
| Remove contact | Removes an existing contact. | The contact can no longer be found. |
| Sort contacts | Adds contacts in an unsorted order. | Contacts are returned alphabetically. |
| Search by name prefix | Searches for contacts beginning with a given prefix. | All matching contacts are returned. |
| Search by phone | Searches using part of a phone number. | The matching contact is returned. |

## 5. Manual Testing

The application was also tested manually through the menu in `main.py`.

The following functions were checked:

- Adding a new contact.
- Finding a contact by name.
- Updating a phone number while keeping other details unchanged.
- Displaying contacts alphabetically.
- Searching by name prefix.
- Searching using part of a phone number.
- Removing a contact.
- Displaying an empty contact book.

The manual tests showed that the main menu functions worked as expected.

## 6. Test Results

The automated tests were run using the following command:

`python -m pytest -v`

The latest test run produced the following result:

**15 passed, 1 warning in 0.05s**

All 15 automated tests passed successfully.

The warning came from a third-party pytest plugin and did not cause any of the application tests to fail.

## 7. Conclusion

The testing process helped identify problems during development. For example, an earlier test found that the phone validation accepted letters in phone numbers. The validation code was corrected, and the test passed afterwards.

Overall, the automated and manual tests provided evidence that the main features of the Contacts App work as expected.
