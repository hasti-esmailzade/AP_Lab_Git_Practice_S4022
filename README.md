# Advanced Programming Lab — Git Practice

Teaching materials for students in the Advanced Programming lab. The repository contains small C++ examples intended for practicing Git and reviewing object-oriented programming concepts.

| Directory | Topic |
| --- | --- |
| `1/` | Classes, operator overloading, copying and resource management |
| `2/` | Score objects, constructors and multi-file compilation |

## Build

A C++17-compatible compiler is sufficient to compile the examples:

```sh
c++ -std=c++17 1/1.cpp -o /tmp/ap-example1
c++ -std=c++17 2/main.cpp 2/Score.cpp -o /tmp/ap-example2
```

These are teaching examples, including intentionally incomplete or problematic code for students to investigate. Compilation does not imply that every exercise is correct at runtime. The original exercise archive is retained in `2.zip`.
