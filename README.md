# LongestValidParentheses
Java solution for the Longest Valid Parentheses problem using a Stack-based approach. The program finds the length of the longest well-formed parentheses substring with O(n) time complexity and O(n) space complexity. Includes sample test cases and clean, well-documented code.

# Longest Valid Parentheses

## Problem Statement
Given a string containing only the characters '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Approach
This solution uses a stack-based approach.

- Push `-1` onto the stack initially.
- Push the index of every `'('`.
- For every `')'`, pop the stack.
- If the stack becomes empty, push the current index.
- Otherwise, calculate the length of the current valid substring using:
  `currentLength = currentIndex - stack.peek()`
- Keep track of the maximum length found.

## Time Complexity
- **O(n)**

## Space Complexity
- **O(n)**

## Sample Input and Output

**Input:**
```
(()
```
**Output:**
```
2
```

**Input:**
```
)()())
```
**Output:**
```
4
```

**Input:**
```

```
**Output:**
```
0
```

## Language
- Java
