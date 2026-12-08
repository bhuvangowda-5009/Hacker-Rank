
# Dynamic Array

## Problem Statement
Given N empty sequences and Q queries, perform two types of operations.

Calculate the sequence index using:

idx = (x XOR lastAnswer) % N

Initially, lastAnswer = 0.

- Type 1: Append y to the sequence at index idx.
- Type 2: Find the element at index (y % sequence size), update lastAnswer with that value, and store it in the result.

Print all values obtained from Type 2 queries.

## C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, q;
    cin >> n >> q;

    vector<vector<int>> arr(n);
    int lastAnswer = 0;

    for (int i = 0; i < q; i++) {
        int type, x, y;
        cin >> type >> x >> y;

        int idx = (x ^ lastAnswer) % n;

        if (type == 1) {
            arr[idx].push_back(y);
        }
        else if (type == 2) {
            lastAnswer = arr[idx][y % arr[idx].size()];
            cout << lastAnswer << endl;
        }
    }

    return 0;
}
```

## Sample Input
```text
2 5
1 0 5
1 1 7
1 0 3
2 1 0
2 1 1
```

## Sample Output
```text
7
3
```

## Complexity Analysis
- Time Complexity: O(N + Q) expected, excluding input storage and output costs.
- Auxiliary Space Complexity: O(N + Q) for the sequences.

## Concepts Used
- Vectors
- 2D Vectors
- Dynamic Arrays
- XOR Operation

## HackerRank Link
https://www.hackerrank.com/challenges/dynamic-array/problem
