
# Diagonal Difference

## Problem Statement
Given a square matrix of size N x N, calculate the absolute difference between the sum of its primary diagonal elements and the sum of its secondary diagonal elements.

- Primary diagonal: Top-left to bottom-right.
- Secondary diagonal: Top-right to bottom-left.

## C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n;
    cin >> n;

    int primary = 0, secondary = 0;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            int x;
            cin >> x;

            if (i == j)
                primary += x;

            if (i + j == n - 1)
                secondary += x;
        }
    }

    cout << abs(primary - secondary);

    return 0;
}
```

## Sample Input
```text
3
11 2 4
4 5 6
10 8 -12
```

## Sample Output
```text
15
```

## Complexity Analysis
- Time Complexity: O(N^2) because the complete matrix is read.
- Auxiliary Space Complexity: O(1).

## Concepts Used
- 2D Arrays
- Matrix Traversal
- Diagonal Elements
- Absolute Difference

## HackerRank Link
https://www.hackerrank.com/challenges/diagonal-difference/problem
