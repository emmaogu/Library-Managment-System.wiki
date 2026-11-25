# Development Log

Work was planned with GitHub Issues #1–#7 and each commit closed or progressed one issue.

| Date | Issue | Work done |
|---|---|---|
| 17/11/2026 | – | Created repository with README and .gitignore |
| 17/11/2026 | #1 | Project structure, Book class with validation, first tests |
| 19/11/2026 | #2 | Hash table with separate chaining and automatic resizing |
| 19/11/2026 | #3 | Merge sort, plus bubble sort as a comparison baseline |
| 19/11/2026 | #4 | Binary search, plus linear search as a comparison baseline |
| 19/11/2026 | #5 | Linked-list reservation queue |
| 19/11/2026 | #6 | Min-heap priority queue for due dates |
| 25/11/2026 | #7 | Library class joining all structures |
| 25/11/2026 | #7 | Command-line menu with sample books |
| 25/11/2026 | #7 | Performance benchmarks and README update |

## Problems found and decisions made
- Two loans with the same due date caused the heap to compare loan records directly, which Python cannot do for all values. Fixed by storing an insertion counter in each heap entry, which also keeps equal dates first-in, first-out.
- Removing a returned loan from the heap would need an O(n) search. Instead, stale entries are skipped when overdue loans are listed (lazy deletion).
- Re-sorting the books for every title search would cost O(n log n) each time. The sorted list is now cached and only rebuilt when the collection changes.