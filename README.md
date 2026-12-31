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
