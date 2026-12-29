# C Embedded Practice

Small, self-contained C examples of the patterns I use in embedded and robotics work. Each folder is one topic with its own code and a short explanation, built with CMake.

## Environment

- C (C11)
- CMake
- GCC (MinGW on Windows, gcc on Ubuntu)

## Topics

| # | Topic | Status |
|---|---|---|
| 01 | Bit manipulation and registers | Planned |
| 02 | Structs, pointers and modular code | Planned |
| 03 | Ring buffer | Planned |
| 04 | State machine | Planned |
| 05 | Simple serial protocol (framing + checksum) | Planned |
| 06 | Multi-file CMake project | Planned |
| 07 | Unit testing in C | Planned |

## Build

```bash
cmake -S . -B build
cmake --build build
```

## Structure

Each topic lives in its own folder:

```
01-bit-manipulation/
├── main.c
└── README.md
```
