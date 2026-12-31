# Library Management System (C)

A console-based **Library Management System written in C** using `struct`s,
dynamic memory allocation, and binary-file persistence (`booklibrary.bin`).

## Features

- Add a book (book number, title, author, pages, category, cost)
- Display books category-wise (`Fictional`, `Physics`, `History`)
- Category-wise total and average book cost
- Look up a book by number
- Delete a book by number / clear all records
- Automatic load from and save to `booklibrary.bin`

## Build & run

```bash
gcc -std=c11 -Wall -Wextra librarymanagement.c -o librarymanagement
./librarymanagement
```

No external libraries are required; only the C standard library. Records persist
in `booklibrary.bin` in the working directory (ignored by git).

## Notes

An unrelated deep-learning notebook folder that had been committed here was
removed to keep this repository focused on the C project.

## License

MIT — see [LICENSE](LICENSE).

### Portability & fixes applied

The original source used Windows-only `getch()` and unsafe `gets()`, appended to
rather than rewrote the binary data file (corrupting it on delete/clear), and freed
the same pointer twice on exit. It now uses a bounded portable `readLine()` helper,
atomic-style full-file snapshots, input validation, and a single `free()` — verified
to compile cleanly with `gcc -std=c11 -Wall -Wextra` and pass AddressSanitizer.
