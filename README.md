# Sequence classes and operator overloading in C++

Seattle University · CPSC 3200 · Object-Oriented Development · Assignment 4

This project explores how C++ classes manage ownership, copying, and operator behavior without standard library containers.

## Class design

| Class | Design decision |
| --- | --- |
| `ArithSeq` | Support inheritance for arithmetic sequences. |
| `DurableSeq` | Replace raw owning pointers with smart pointers. |
| `AsymPattern` | Adapt the existing pattern class to the new operator requirements. |

## Implementation and tests

- Use `std::unique_ptr` and `std::shared_ptr` to express ownership.
- Define when objects can be copied and when copying must be disabled.
- Implement comparison, increment, decrement, indexing, addition, and stream output where each operation applies.
- Use the test driver to check operator behavior, deep copies, and different class configurations.

[View my portfolio](https://diffeqsolver.github.io/personal-site/)
