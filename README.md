# Longest Valid Parentheses

A Python solution to find the length of the longest valid (well-formed) parentheses substring.

## Problem Statement
Given a string containing only `(` and `)`, find the length of the longest valid parentheses substring.

## Approach
This problem is solved using a **Stack** data structure.

- Initialize a stack with `-1`.
- Push the index of every opening bracket `(`.
- For every closing bracket `)`, pop the stack.
- If the stack becomes empty, push the current index.
- Otherwise, calculate the valid substring length and update the maximum length.

## Example

**Input:**
```text
)()())
```

**Output:**
```text
4
```

**Explanation:** The longest valid substring is `()()` with length `4`.

## Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Technology Used
- Python 3
- Stack Data Structure

## How to Run

```bash
python solution.py
```

