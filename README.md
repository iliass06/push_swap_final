*This project has been created as part of the 42 curriculum by iel-fadi.*

# Push_swap

## Description

**Push_swap** is an algorithmic project at 42 that challenges students to sort data on a stack, with a limited set of instructions, using the lowest possible number of actions. The primary goal is to manipulate various types of algorithms and choose the most appropriate solution for an optimized data sorting process.

This project implements a sorting program that calculates and outputs the precise sequence of operations (like `sa`, `pb`, `ra`, etc.) required to sort an initial stack of random integers in ascending order using strictly two stacks (Stack A and Stack B).

## Instructions

Relevant information about compilation and execution:

### Compilation
To compile the project, you can use the provided Makefile.

**Standard Version:**
> `make`

**Cleanup commands:**
> `make clean` (removes object files)
> `make fclean` (removes object files and the executable)
> `make re` (recompiles the entire project)

### Execution
Once compiled, you can run the executable by passing a list of integers as arguments:
> `./push_swap 42 7 15 3 99`

Or as a single formatted string:
> `./push_swap "42 7 15 3 99"`
## Resources

### References
* **[Radix Sort Algorithm (W3Schools)](https://www.w3schools.com/dsa/dsa_algo_radixsort.php)**: Documentation and step-by-step visual explanation of the non-comparative integer sorting algorithm.
* **[Bitwise Operators in C/C++ (GeeksforGeeks)](https://www.geeksforgeeks.org/bitwise-operators-in-c-cpp/)**: Reference and examples for the `>>` (right shift) and `&` (bitwise AND) operators.
* **[Know Thy Complexities! (Big-O Cheat Sheet)](https://www.bigocheatsheet.com/)**: A visual guide to Big O notation to evaluate time and space complexity of sorting algorithms.

### AI Usage
As permitted by the subject, AI was used as a learning assistant for specific tasks:
* **Algorithmic Theory**: Used to clarify the time and space complexity of the Radix Sort algorithm and the mathematical logic behind sorting from the Least Significant Bit (LSB) to the Most Significant Bit (MSB).
* **Bitwise Mechanics**: Used to understand how bitwise operators interact with binary representations in memory.
* **Debugging & Environment**: Used to troubleshoot logical flaws in edge-case functions.

## Algorithm Explanation & Justification

A detailed explanation and justification of the algorithm selected for this project:

### The Approach
The core logic relies on the **Radix Sort** algorithm operating in Base 2 (Binary).
1.  **Indexing:** Before sorting, the function simplifies the input by replacing each number with its rank/index (from 0 to N-1). This ensures the algorithm only deals with small, positive, and contiguous integers regardless of the initial input.
2.  **Bit-by-Bit Sorting:** The algorithm sorts the numbers by analyzing them one bit at a time, starting from the Least Significant Bit (LSB) up to the Most Significant Bit (MSB). It uses the `>>` and `& 1` operators to isolate and read the current bit.
3.  **Stack Dispatching:** For each bit, if a number's bit is 0, it is pushed to Stack B (`pb`). If it is 1, it is rotated to the bottom of Stack A (`ra`). After checking all numbers for the current bit, everything in Stack B is pushed back to Stack A (`pa`), and the process repeats for the next bit.

### Justification of Choices
* **Radix Sort:** Selected because it provides a highly stable and predictable time complexity of O(d * n), making it very efficient for larger sets of numbers (like the 500 numbers test) without relying on complex comparative decision trees.
* **Base 2 (Binary):** Chosen because the project strictly limits memory structures to only two stacks (A and B). Base 2 perfectly matches this constraint, effectively using Stack B as the "0" bucket and Stack A as the "1" bucket.
* **LSB First:** Starting from the Least Significant Bit ensures the stability of the sort. It groups numbers by smaller details first, allowing the final Most Significant Bit pass to separate the largest values without destroying the meticulously sorted internal order established in previous passes.