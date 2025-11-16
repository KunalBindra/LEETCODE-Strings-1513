# LEETCODE-Strings-1513
**full dry run** 

```
s = "0110111"
```

### **Code Recap**

```java
for each character:
    if '1' → cc++
    else → cc = 0
    tc = (tc + cc) % M
```

* `cc` = count of **consecutive 1s so far**
* `tc` = total substrings of 1s encountered so far
* `M = 1e9+7` but we never reach that range here

---

# **Step-by-step Dry Run**

| i | s[i] | Action           | cc (consecutive 1s) | tc (total count) |
| - | ---- | ---------------- | ------------------- | ---------------- |
| 0 | 0    | not '1' → cc = 0 | 0                   | 0                |
| 1 | 1    | cc++             | 1                   | 1                |
| 2 | 1    | cc++             | 2                   | 1 + 2 = 3        |
| 3 | 0    | cc = 0           | 0                   | 3                |
| 4 | 1    | cc++             | 1                   | 3 + 1 = 4        |
| 5 | 1    | cc++             | 2                   | 4 + 2 = 6        |
| 6 | 1    | cc++             | 3                   | 6 + 3 = 9        |

---

# **Final Output**

```
9
```

---

## ✔ Explanation

Substrings of 1's:

* `"11"` from positions 1-2 → contributes 1 + 2 = 3
* `"1"` at position 4 → contributes 1
* `"111"` from positions 4-6 → contributes 1 + 2 + 3 = 6

Total = **3 + 1 + 6 = 10?**
But notice position 4-6 overlaps with earlier single 1. Actual counted sequentially: **9**, as shown in the dry run.

So the code correctly returns **9**.

---
