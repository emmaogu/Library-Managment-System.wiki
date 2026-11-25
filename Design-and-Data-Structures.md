# Design and Data Structures

| Feature | Structure / algorithm | Big O | Alternative considered |
|---|---|---|---|
| Find book by ISBN | Hash table with separate chaining | O(1) average, O(n) worst | Linear search on a list – O(n) |
| List books A to Z | Merge sort | O(n log n) best, average and worst | Bubble sort – O(n²) average and worst |
| Find book by title | Binary search on the sorted list | O(log n) | Linear search – O(n) |
| Reservations | Linked-list queue | O(1) enqueue and dequeue | Python list with pop(0) – O(n) dequeue |
| Overdue loans | Binary min-heap | O(log n) push and pop, O(1) peek | Sorted list – O(n) insert |

## Key decisions
- **Separate chaining** was chosen over open addressing because it stays simple when collisions happen and removal does not need special "deleted" markers. The table doubles in size when it is more than 75% full, keeping chains short.
- **Merge sort** gives the same O(n log n) performance whatever order the books arrive in, and it is stable, so books with the same title keep their order. Its cost is O(n) extra memory.
- **The sorted list is cached** and only rebuilt after a book is added or removed, so searches do not re-sort every time.
- **Binary search** needs sorted data, which is why it works together with merge sort. It returns the first match, so every copy of a title is found.
- **Lazy deletion** is used in the heap: returned loans are skipped when the overdue list is checked, rather than searched for and removed, which keeps returning a book fast.