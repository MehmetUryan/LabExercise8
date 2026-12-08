Your Name: Mehmet Uryan
Your Student ID: 240446021
Your Date: 08.12.2026

# Lab 8 - Sorting Algorithms

## Exercise 1 - Questions

| Operation | Time Complexity |
| --- | --- |
| Merge Sort | O(n log n) |
| Examining consecutive groups | O(n) |

### Why is Merge Sort O(n log n)?
Because the array is divided into two halves recursively which takes log n levels and at each level merging all elements back together takes O(n) time so total complexity is O(n log n)

### Why is examining the groups O(n)?
Because it uses a single loop that runs n - m + 1 times and each step only calculates the difference between two elements in O(1) time so it takes O(n) in total
```[cite: 18]