# Multi-threaded calculator

A command-line calculator in C (`Calculator3.c`). Each operation is its own function, started in a POSIX thread with `pthread_create` and awaited with `pthread_join`. It was written as a threads exercise: one thread does one calculation, so it isn't parallel for speed.

Operations: sum, subtract, multiply, divide, square, cube, square root, power, area of a square, rectangle, triangle and circle, percentage, and a GPA calculator that takes grades and credit hours per subject.

## Build and run

```
clang -Wno-int-conversion Calculator3.c -o calculator -lpthread -lm
./calculator
```

`gcc` works the same way. The `-Wno-int-conversion` flag is needed on recent compilers: the GPA code passes a `char` where a pointer is expected, which older compilers accepted with a warning and current clang (and gcc 14) reject as an error. I left the source as it was. Needs a POSIX system (Linux or macOS), and input comes from the terminal via `scanf`.
