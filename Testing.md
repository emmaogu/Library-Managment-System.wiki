# Testing

Tests are written with pytest and run with:

    python -m pytest -v

There are 114 tests covering every data structure, the Library class and the menu.

## Types of test
| Type | Examples |
|---|---|
| Normal cases | Adding and finding a book, sorting a list, serving reservations in order |
| Boundary cases | Empty structures, a single item, already-sorted and reverse-sorted lists, first/middle/last items, duplicate titles |
| Failure cases | Missing ISBN or title, None keys, removing a missing book, dequeuing from an empty queue, borrowing a book already on loan |

## Test cases from the brief
| Brief requirement | How it is tested |
|---|---|
| Empty data structure | `test_empty_table`, `test_empty_list`, `test_new_queue_is_empty`, `test_new_heap_is_empty`, `test_empty_library` |
| Zero or null values | `test_zero_and_empty_values_are_stored`, `test_all_zero_values`, `test_none_key_is_rejected`, `test_missing_isbn_is_rejected` |
| 1,000,000 values | `test_one_million_items` (queue), `test_binary_search_on_large_list`, and the benchmarks up to 1,000,000 books |
| Values over 64 bits | `test_integer_key_larger_than_64_bits`, `test_integers_larger_than_64_bits`, `test_priorities_larger_than_64_bits` – Python integers have no fixed size, so 2**100 is handled correctly |