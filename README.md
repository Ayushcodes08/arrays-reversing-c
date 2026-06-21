# Array Reversal in C

## Overview

This program demonstrates how to reverse an array in C using the **two-pointer technique**. Instead of creating a new array, the program swaps elements from both ends of the array and reverses it in place.

## How It Works

The `reverse()` function uses two variables:

* `start` → points to the first element of the array.
* `end` → points to the last element of the array.

The function repeatedly:

1. Swaps the elements at `start` and `end`.
2. Increments `start`.
3. Decrements `end`.
4. Continues until `start` becomes greater than or equal to `end`.

### Example

Original Array:

```text
1 2 3 4 5 6 7
```

After Reversal:

```text
7 6 5 4 3 2 1
```

## Code Structure

### `reverse(int arr[], int n)`

Reverses the array in place.

**Parameters:**

* `arr[]` : Array to be reversed.
* `n` : Number of elements in the array.

### `main()`

1. Creates an array.
2. Prints the original array.
3. Calls the `reverse()` function.
4. Prints the reversed array.

## Time and Space Complexity

| Complexity       | Value |
| ---------------- | ----- |
| Time Complexity  | O(n)  |
| Space Complexity | O(1)  |

* **O(n)** because each element is visited at most once.
* **O(1)** because no extra array is used.

## Output

```text
1 2 3 4 5 6 7
7, 6, 5, 4, 3, 2, 1,
```

## Concepts Used

* Arrays
* Functions
* Pointers (array passing)
* Looping (`while`)
* Swapping variables
* Two-pointer algorithm

## Learning Objective

This project helps beginners understand:

* How arrays are passed to functions in C.
* In-place modification of arrays.
* The two-pointer technique for efficient array manipulation.
