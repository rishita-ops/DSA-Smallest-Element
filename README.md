# DSA — Smallest Number in an Array

A clean, focused C++ implementation that finds the **smallest element** in an array using a single linear pass with a running minimum. This is the direct companion to the **Largest Number in Array** problem in this series — structurally identical, with one operator changed from `>` to `<`. Together they form the complete foundation of the **running extremum** pattern — one of the most reused building blocks in array algorithm design.

---

## Problem Statement

Given an array of `n` integers entered by the user, find and return the **smallest element** present in it.

**Example Input:**
```
Enter the size of the array: 6
Enter the elements of the array: 8 3 7 1 5 4
```

**Example Output:**
```
The smallest element in the array is: 1
```

---

## The Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int n;
    cout << "Enter the size of the array: ";
    cin >> n;

    int arr[n];
    cout << "Enter the elements of the array: ";
    for(int i = 0; i < n; i++)
        cin >> arr[i];

    int smallest = arr[0];

    for(int i = 1; i < n; i++)
    {
        if(arr[i] < smallest)
            smallest = arr[i];
    }

    cout << "The smallest element in the array is: " << smallest << endl;
    return 0;
}
```

---

## How It Works

1. **Read input** — The user provides `n` and fills the array.
2. **Initialize minimum** — `smallest` is set to `arr[0]`, the first element, as the initial candidate.
3. **Single-pass traversal** — Starting from index `1`, each element is compared against `smallest`. If a smaller value is found, it replaces the current minimum.
4. **Output** — After one full pass, `smallest` holds the answer.

---

## The One-Character Difference From Largest Number

The Largest Number program uses:
```cpp
int largest = arr[0];
if(arr[i] > largest) largest = arr[i];
```

This program uses:
```cpp
int smallest = arr[0];
if(arr[i] < smallest) smallest = arr[i];
```

`>` becomes `<`. The initialization, loop structure, boundary, and output are byte-for-byte identical. This is intentional — both problems share the same **running extremum** pattern. The operator is the only thing that changes with the goal.

---

## Algorithm (Pseudocode)

```
read n
read arr[0..n-1]

smallest ← arr[0]

for i from 1 to n-1:
    if arr[i] < smallest:
        smallest ← arr[i]

print smallest
```

---

## Dry Run

**Input:** `arr[] = {8, 3, 7, 1, 5, 4}`, `n = 6`

| Iteration | `arr[i]` | `smallest` (before) | `arr[i] < smallest`? | `smallest` (after) |
|-----------|----------|---------------------|----------------------|--------------------|
| Init      | —        | 8                   | —                    | 8                  |
| i = 1     | 3        | 8                   | ✅                   | 3                  |
| i = 2     | 7        | 3                   | ❌                   | 3                  |
| i = 3     | 1        | 3                   | ✅                   | **1**              |
| i = 4     | 5        | 1                   | ❌                   | 1                  |
| i = 5     | 4        | 1                   | ❌                   | 1                  |

**Output:** `The smallest element in the array is: 1` ✅

---

## Why `smallest = arr[0]` — The Initialization Detail

Initializing `smallest` to `arr[0]` rather than a fixed constant like `INT_MAX` or `0` is the correct approach — and the reason is the same as in the Largest Number problem but more intuitively obvious here.

If `smallest` were initialized to `0`:

```
arr[] = {3, 5, 7, 2, 9}
Initial smallest = 0

All elements are > 0, so the condition arr[i] < smallest
never triggers. Output: 0 — which isn't even in the array. ❌
```

If `smallest` were initialized to `INT_MAX` (2,147,483,647):

```
arr[] = {3, 5, 7, 2, 9}
First comparison: 3 < INT_MAX → smallest = 3 ✅
```

`INT_MAX` works correctly but is unnecessary — `arr[0]` is always a valid array element and is the simplest correct choice. The loop then starts at `i = 1`, skipping the already-initialized first element.

| Initialization | Works for all-positive? | Works for all-negative? | Works for mixed? |
|---------------|------------------------|------------------------|-----------------|
| `0`           | ❌ — returns 0 if all elements > 0 | ❌ | ❌ |
| `INT_MAX`     | ✅                      | ✅                      | ✅               |
| `arr[0]` *(this code)* | ✅               | ✅                      | ✅               |

`arr[0]` is the cleanest correct choice — no magic constants, no header dependencies.

---

## Complexity Analysis

| Metric | Complexity |
|--------|------------|
| Time   | **O(n)** — single pass through the array; `n-1` comparisons total |
| Space  | **O(n)** — array of size `n` stored in memory; O(1) auxiliary — only `smallest` maintained |

> **Best case:** The smallest element is `arr[0]` — `smallest` is set on initialization and never updated again. Still O(n) since the full array must be scanned to confirm no smaller value exists.

> **Worst case:** The smallest element is the last element — `smallest` is updated on every iteration. Still O(n).

---

## Edge Cases

| Scenario | Behavior |
|----------|----------|
| Single element (`n = 1`) | Loop doesn't execute; `smallest = arr[0]` returned directly ✅ |
| All elements equal `{5, 5, 5}` | No update triggered; first element returned ✅ |
| Already sorted ascending `{1, 2, 3, 4}` | `smallest = arr[0] = 1`; no update needed ✅ |
| Already sorted descending `{9, 7, 5, 3, 1}` | Updated on every iteration; correctly returns `1` ✅ |
| All negative `{-3, -7, -1, -5}` | Since `smallest = arr[0] = -3`, updates to `-7` at `i=1` ✅ |
| Mixed positive and negative `{4, -2, 7, -9, 3}` | Correctly returns `-9` ✅ |
| `n = 0` | ⚠️ `arr[0]` access before loop is undefined behavior — VLA of size 0 |

**All-Negative Example:**
```
Enter the size of the array: 4
Enter the elements of the array: -3 -7 -1 -5
The smallest element in the array is: -7   ✅
```

Correct because `smallest` starts at `arr[0] = -3` — a real array element — not at `0`, which would falsely "win" over all negatives.

---

## Relationship to the Largest Number Problem

These two programs are the only pair in this series that are **structurally identical** — one character separates them:

| Property | Largest Number | **Smallest Number** |
|----------|---------------|---------------------|
| Init     | `largest = arr[0]` | `smallest = arr[0]` |
| Condition | `arr[i] > largest` | `arr[i] < smallest` |
| Updates  | When a bigger value found | When a smaller value found |
| Wrong init risk | `largest = 0` fails for all-negative | `smallest = 0` fails for all-positive |
| Output   | Maximum element | Minimum element |

Running both in one pass — tracking `smallest` and `largest` simultaneously — is a natural extension that finds both extremes in a single O(n) traversal with two variables.

---

## Finding Both Min and Max in One Pass

Since the two problems are identical in structure, combining them is straightforward:

```cpp
int smallest = arr[0];
int largest  = arr[0];

for(int i = 1; i < n; i++)
{
    if(arr[i] < smallest) smallest = arr[i];
    if(arr[i] > largest)  largest  = arr[i];
}

cout << "Smallest: " << smallest << endl;
cout << "Largest:  " << largest  << endl;
```

Same O(n) time, same O(1) auxiliary space — two extremes for the cost of one pass.

---

## Repository Structure

```
DSA-Smallest-Number-In-Array/
│
├── smallest_number.cpp     # Main C++ implementation
└── README.md               # Project documentation
```

---

## How to Compile and Run

**Prerequisites:** GCC / G++

```bash
# Clone the repository
git clone https://github.com/rishita-ops/DSA-Smallest-Number-In-Array.git
cd DSA-Smallest-Number-In-Array

# Compile
g++ smallest_number.cpp -o smallest_number

# Run
./smallest_number
```

**On Windows:**
```bash
g++ smallest_number.cpp -o smallest_number.exe
smallest_number.exe
```

---

## Key Concepts Covered

- **Running minimum** — maintaining a candidate answer across iterations without extra storage
- **Guard initialization with `arr[0]`** — why the first element is the correct and cleanest starting candidate
- **`i = 1` loop start** — skipping the already-initialized first element
- **Single-pass linear scan** — O(n) traversal with no backtracking
- **Symmetry with the largest number problem** — same pattern, one operator changed
- **Combined min-max in one pass** — tracking both extremes simultaneously
- **VLA (`int arr[n]`)** — GCC extension; prefer `std::vector<int>` for portable C++
- **`bits/stdc++.h`** — only `<iostream>` is needed here

---

## Why This Problem Matters in DSA

The running minimum pattern is the direct foundation of:

| Problem / Concept | Connection |
|-------------------|------------|
| **Best Time to Buy and Sell Stock I** (LeetCode #121) | Track running minimum buy price while scanning for maximum sell profit — this exact pattern |
| **Minimum Difference in Array** | Find min and max, return their difference |
| **Trapping Rain Water** (LeetCode #42) | Precompute left-min and right-min arrays — running minimum applied from both directions |
| **Sliding Window Minimum** (LeetCode #239) | Running minimum over a moving window — uses deque, built on this intuition |
| **Greedy algorithms** | Many greedy choices reduce to "take the local minimum" — exactly this update rule |
| **Range Minimum Query** | Segment trees and sparse tables answer "what is the minimum in range [l,r]?" — built on this base case |

The running minimum is to minimum-finding what binary search is to searching — the fundamental primitive everything else is built on.

---

## Contributing

Contributions are welcome. Consider adding:
- A version that also **returns the index** of the smallest element
- A **combined min-max** version finding both in a single pass
- A **second smallest element** version
- Input validation for `n = 0`
- Implementations in Python, Java, or JavaScript

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature description"
git push origin feature/your-feature
# Then open a Pull Request
```

---

## License

This project is open-source and available under the [MIT License](LICENSE).

---

*Part of a structured DSA practice series — fundamentals, done right.*
