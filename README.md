**Overview**

This project demonstrates the Binary Search algorithm implemented in Python.
It also includes a time complexity visualization using Matplotlib to show why Binary Search runs in O(log n) time.

The goal of this project is to:

Understand how Binary Search works

Learn the concept of logarithmic time complexity

Visualize algorithm performance using graphs

**What is Binary Search?**

Binary Search is an efficient searching algorithm used to find an element in a sorted array.

Instead of checking every element one by one, it:

Finds the middle element

Compares it with the target

Discards half of the array

Repeats the process

Because the search space is reduced by half every time, it runs in logarithmic time.

**How the Algorithm Works (Step-by-Step)**
Set:

left = 0

right = len(arr) - 1

While left <= right:

Calculate middle index
mid = (left + right) // 2

Compare:

If arr[mid] == target → return index

If arr[mid] < target → move to right half

If arr[mid] > target → move to left half

If not found → return -1
