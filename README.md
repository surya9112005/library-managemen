# Library Management System (C)

> **Specialty:** A portable, self-contained **console C application** using
> `struct`s, `malloc`, category-wise analytics, and binary-file persistence.

## What this repository is

A single-file C program (`librarymanagement.c`) for managing up to `MAX_BOOKS = 10`
books. It loads records from `booklibrary.bin` at startup, presents a numbered menu,
and saves a full snapshot after mutations.

## Specialties & features

- **Book record model:** `bookNumber`, `bookTitle[50]`, `author[50]`, `numPages`,
  `enum Category` (`Fictional`, `Physics`, `History`), `bookCost`
- **7 menu operations:** add a book, category-wise listing, category-wise total &
  average cost, lookup by book number, delete by number, clear all, exit
- **Binary persistence:** `saveBookDetailsToFile()` writes a full snapshot (`"wb"`),
  `loadBookDetailsFromFile()` reloads with a `MAX_BOOKS` bounds check
- **Dynamic allocation:** `malloc(MAX_BOOKS * sizeof(struct Book))` with a single
  `free()` at program exit
- **Portable & safe:** replaced Windows-only `getch()` and unsafe `gets()` with a
  bounded `readLine()` helper; fixed input-validation bugs, EOF loops, and
  double-free. Compiles clean with `-Wall -Wextra` and passes AddressSanitizer.

## Build & run

```bash
gcc -std=c11 -Wall -Wextra librarymanagement.c -o librarymanagement
./librarymanagement
```

No third-party libraries required. `booklibrary.bin` is created in the working
directory and ignored by git.

## Function map

| Function | Responsibility |
| --- | --- |
| `readLine()` | Bounded, portable line input with newline stripping |
| `saveBookDetails()` | Validated interactive add (returns 1 only on success) |
| `displayCategoryWiseList()` | Prints Fictional / Physics / History sections |
| `displayCategoryWiseTotalAndAverage()` | Cost aggregation for one category |
| `displayBookDetails()` | Lookup by book number |
| `deleteBook()` | Shift-remove + decrement count |
| `clearAllBooks()` | Reset count to 0 |
| `saveBookDetailsToFile()` / `loadBookDetailsFromFile()` | Binary snapshot I/O |

## Notes

An unrelated deep-learning notebook folder previously committed here was removed
to keep this repository focused on the C project.

## License

MIT — see [LICENSE](LICENSE).
