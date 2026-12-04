# Big O Analysis

## 1. What is Big O Notation?

Big O notation describes how an algorithm's running time or memory usage changes as the amount of data increases.

In this project, the variable `n` represents the number of contacts being stored or processed.

It helps compare algorithms and understand which ones are more suitable when the contact book becomes larger.

## 2. Hash Map Complexity

The custom Hash Map uses separate chaining to store contacts.

| Operation | Average Time Complexity | Worst-case Time Complexity |
|---|---|---|
| Put (insert) | O(1) amortised | O(n) |
| Get (find) | O(1) | O(n) |
| Remove | O(1) | O(n) |
| Contains | O(1) | O(n) |

The average performance is O(1) because the hash function normally allows the application to access a small bucket directly.

The worst case is O(n) because multiple keys could be placed in the same bucket due to collisions. The application would then need to check the entries one by one.

The Hash Map also resizes when its load factor exceeds 0.75. Resizing requires reinserting the existing entries, which takes O(n) time for that operation.

## 3. Sorting Algorithm Complexity

The project includes two sorting algorithms.

| Algorithm | Best Case | Average Case | Worst Case | Extra Space |
|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Bubble Sort | O(n²) | O(n²) | O(n²) | O(n) |

### Merge Sort

Merge Sort repeatedly divides the list into smaller sections and merges them back together in the correct order.

Its time complexity is O(n log n), which makes it more efficient than Bubble Sort when sorting larger lists.

It requires O(n) additional space because it creates smaller lists and a result list during sorting.

### Bubble Sort

Bubble Sort compares neighbouring elements and swaps them when they are in the wrong order.

Its time complexity is O(n²) because it uses nested loops to compare elements.

The implementation also creates a copy of the original list, which requires O(n) extra space.

Bubble Sort is less suitable for large contact lists, but it provides a useful comparison with Merge Sort.

## 4. Binary Search Complexity

The `lower_bound` function uses Binary Search to find the first position where a contact name is not alphabetically smaller than the search prefix.

| Operation | Time Complexity | Extra Space |
|---|---|---|
| Lower Bound (Binary Search) | O(log n) | O(1) |

Binary Search repeatedly divides the search range in half. This means it does not need to check every contact individually.

However, the list must already be sorted for Binary Search to work correctly.

## 5. Contact Book Operations

The ContactBook class combines the Hash Map, Merge Sort and Binary Search.

| Operation | Time Complexity |
|---|---|
| Add contact | O(1) average |
| Find contact | O(1) average |
| Remove contact | O(1) average |
| Update contact | O(1) average |
| Display sorted contacts | O(n log n) when sorting is required |
| Search by name prefix | O(log n + k) when sorted cache exists |
| Search by phone number | O(n) for bounded phone-number lengths |

Here, `k` represents the number of contacts matching the requested name prefix.

The contact book uses a sorted cache. This means it does not need to sort the contacts again if the contact list has not changed.

When a contact is added, updated or removed, the cache is cleared. The next operation that needs sorted contacts must sort the list again, taking O(n log n) time.

Phone searching checks each contact, so its running time increases with the number of contacts.

## 6. Overall Performance

The project uses different algorithms for different tasks.

The Hash Map provides fast average contact retrieval, while Merge Sort provides efficient alphabetical ordering. Binary Search reduces the amount of work needed to find the starting point for a prefix search.

Bubble Sort is less efficient for larger lists because its running time grows quadratically.

Overall, the combination of these algorithms helps the application manage and search contacts efficiently as the amount of data increases.