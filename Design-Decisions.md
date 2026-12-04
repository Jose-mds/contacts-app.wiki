
# Design Decisions

## 1. Hash Map

I decided to use a custom Hash Map to store the contacts in the application. Each contact is stored using their name as the key, which makes it possible to find contacts without searching through the entire contact list.

The Hash Map uses a technique called separate chaining to handle collisions. This means that if two keys produce the same bucket index, both entries can be stored in the same bucket.

The Hash Map starts with a capacity of 8 and automatically doubles its capacity when the load factor becomes greater than 0.75.

**Why I chose it:**

- It provides fast average lookup, insertion and removal.
- It demonstrates how a data structure can be implemented rather than relying on Python's built-in dictionary.
- Separate chaining allows multiple entries to be stored when collisions occur.

An alternative would have been to use a Python list. However, finding a contact in a list would require checking entries one by one.

## 2. Merge Sort

Merge Sort is used to arrange contacts alphabetically by name.

It works by repeatedly dividing a list into smaller parts until each part contains one item. These smaller lists are then merged back together in the correct order.

**Why I chose it:**

- It has a time complexity of O(n log n).
- It performs efficiently with larger lists compared with Bubble Sort.
- It produces a sorted list that can also be used by the prefix search feature.

## 3. Bubble Sort

Bubble Sort was implemented as an alternative sorting algorithm.

It repeatedly compares neighbouring items and swaps them when they are in the wrong order. This continues until the list has been processed.

**Why I included it:**

- It provides a simple sorting algorithm to compare against Merge Sort.
- Its implementation is straightforward to understand.
- It helps demonstrate the difference between O(n²) and O(n log n) sorting algorithms.

Bubble Sort is not used as the main sorting method in the contact book because it becomes less efficient as the number of contacts increases.

## 4. Binary Search

Binary Search is used through the lower_bound function to support searching for contacts by name prefix.

Instead of checking every contact from the beginning, the algorithm repeatedly divides the search range to find the first position where a contact name is not alphabetically smaller than the requested prefix.

The application then checks the contacts from that position until the names no longer match the prefix.

**Why I chose it:**

- It reduces the number of comparisons needed to find the starting position.
- It has a time complexity of O(log n).
- It works with the alphabetically sorted contact list.

## 5. Sorted Cache

The ContactBook class uses a sorted cache to avoid sorting the contacts every time they are displayed or searched by prefix.

Once the contacts have been sorted, the result is stored. If a contact is added, updated or removed, the cache is cleared so that the next operation can generate an updated sorted list.

This avoids unnecessary sorting when the contact list has not changed.

## 6. Overall Design

The application combines different data structures and algorithms to manage contacts efficiently.

The custom Hash Map handles storing and retrieving contacts, Merge Sort arranges them alphabetically, and Binary Search helps locate contacts by name prefix.

Bubble Sort is included to provide an alternative sorting method for performance comparison.
