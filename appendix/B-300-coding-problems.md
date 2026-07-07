# Appendix B — 300 Coding Problems

> **How to use this appendix.** 300 interview coding problems grouped by pattern. Each entry gives a **title**, **difficulty** (Easy · Medium · Hard), a one-line **statement**, the **key idea**, **time & space complexity**, and a C++ solution. Solutions are written as self-contained functions (add `#include <bits/stdc++.h>` and `using namespace std;` to compile, or the specific headers shown). All code targets C++17/20 and compiles with `g++ -std=c++20 -Wall -Wextra`.
>
> Standard scaffolding used throughout:
> ```cpp
> #include <bits/stdc++.h>
> using namespace std;
> struct ListNode { int val; ListNode* next; ListNode(int v=0, ListNode* n=nullptr):val(v),next(n){} };
> struct TreeNode { int val; TreeNode* left; TreeNode* right; TreeNode(int v=0):val(v),left(nullptr),right(nullptr){} };
> ```

## Group Index

| # | Group | Problems | Range |
|---|-------|:--------:|:-----:|
| 1 | Arrays & Strings | 40 | 1–40 |
| 2 | Linked Lists | 20 | 41–60 |
| 3 | Stacks & Queues | 18 | 61–78 |
| 4 | Trees | 28 | 79–106 |
| 5 | Graphs | 26 | 107–132 |
| 6 | Heaps / Priority Queues | 15 | 133–147 |
| 7 | Hashing | 18 | 148–165 |
| 8 | Two Pointers | 16 | 166–181 |
| 9 | Sliding Window | 14 | 182–195 |
| 10 | Binary Search | 18 | 196–213 |
| 11 | Recursion & Backtracking | 19 | 214–232 |
| 12 | Greedy | 16 | 233–248 |
| 13 | Dynamic Programming | 30 | 249–278 |
| 14 | Bit Manipulation | 12 | 279–290 |
| 15 | Design | 10 | 291–300 |
| | **Total** | **300** | |

---

## Group 1 — Arrays & Strings (40 problems: 1–40)

### 1. Two Sum · Easy
**Statement:** Return indices of the two numbers that add up to a target.
**Key idea:** Hash map from value → index; for each `x`, look for `target - x` seen before.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> twoSum(vector<int>& a, int target) {
    unordered_map<int,int> seen;
    for (int i = 0; i < (int)a.size(); ++i) {
        auto it = seen.find(target - a[i]);
        if (it != seen.end()) return {it->second, i};
        seen[a[i]] = i;
    }
    return {};
}
```

### 2. Best Time to Buy and Sell Stock · Easy
**Statement:** Maximize profit from one buy and one later sell.
**Key idea:** Track the minimum price so far and the best profit at each step.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxProfit(vector<int>& p) {
    int minPrice = INT_MAX, best = 0;
    for (int x : p) { minPrice = min(minPrice, x); best = max(best, x - minPrice); }
    return best;
}
```

### 3. Maximum Subarray (Kadane) · Medium
**Statement:** Find the contiguous subarray with the largest sum.
**Key idea:** Kadane — extend or restart: `cur = max(x, cur + x)`.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxSubArray(vector<int>& a) {
    int cur = a[0], best = a[0];
    for (int i = 1; i < (int)a.size(); ++i) { cur = max(a[i], cur + a[i]); best = max(best, cur); }
    return best;
}
```

### 4. Move Zeroes · Easy
**Statement:** Move all zeros to the end, preserving order of non-zeros.
**Key idea:** Two pointers — write index for non-zeros, then fill zeros.
**Complexity:** Time O(n), Space O(1).
```cpp
void moveZeroes(vector<int>& a) {
    int w = 0;
    for (int x : a) if (x != 0) a[w++] = x;
    while (w < (int)a.size()) a[w++] = 0;
}
```

### 5. Product of Array Except Self · Medium
**Statement:** Return array where each element is the product of all others (no division).
**Key idea:** Prefix products left-to-right, then multiply by suffix products right-to-left.
**Complexity:** Time O(n), Space O(1) extra (output aside).
```cpp
vector<int> productExceptSelf(vector<int>& a) {
    int n = a.size();
    vector<int> res(n, 1);
    for (int i = 1; i < n; ++i) res[i] = res[i-1] * a[i-1];
    int suf = 1;
    for (int i = n - 1; i >= 0; --i) { res[i] *= suf; suf *= a[i]; }
    return res;
}
```

### 6. Rotate Array by k · Medium
**Statement:** Rotate the array to the right by k steps in place.
**Key idea:** Reverse whole array, then reverse first k and the rest.
**Complexity:** Time O(n), Space O(1).
```cpp
void rotate(vector<int>& a, int k) {
    int n = a.size(); k %= n;
    reverse(a.begin(), a.end());
    reverse(a.begin(), a.begin() + k);
    reverse(a.begin() + k, a.end());
}
```

### 7. Contains Duplicate · Easy
**Statement:** Return true if any value appears at least twice.
**Key idea:** Insert into a hash set; duplicate detected on failed insert.
**Complexity:** Time O(n), Space O(n).
```cpp
bool containsDuplicate(vector<int>& a) {
    unordered_set<int> s;
    for (int x : a) if (!s.insert(x).second) return true;
    return false;
}
```

### 8. Merge Sorted Array · Easy
**Statement:** Merge sorted `b` into `a` (which has trailing space) in place.
**Key idea:** Fill from the back to avoid overwriting unmerged elements.
**Complexity:** Time O(m+n), Space O(1).
```cpp
void merge(vector<int>& a, int m, vector<int>& b, int n) {
    int i = m - 1, j = n - 1, k = m + n - 1;
    while (j >= 0) a[k--] = (i >= 0 && a[i] > b[j]) ? a[i--] : b[j--];
}
```

### 9. Merge Intervals · Medium
**Statement:** Merge all overlapping intervals.
**Key idea:** Sort by start; extend the last merged interval when it overlaps.
**Complexity:** Time O(n log n), Space O(n).
```cpp
vector<vector<int>> mergeIntervals(vector<vector<int>>& v) {
    sort(v.begin(), v.end());
    vector<vector<int>> res;
    for (auto& iv : v) {
        if (!res.empty() && iv[0] <= res.back()[1]) res.back()[1] = max(res.back()[1], iv[1]);
        else res.push_back(iv);
    }
    return res;
}
```

### 10. Insert Interval · Medium
**Statement:** Insert a new interval into a sorted non-overlapping list and merge.
**Key idea:** Add all before, merge overlapping, add all after.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<vector<int>> insert(vector<vector<int>>& v, vector<int> ni) {
    vector<vector<int>> res; int i = 0, n = v.size();
    while (i < n && v[i][1] < ni[0]) res.push_back(v[i++]);
    while (i < n && v[i][0] <= ni[1]) { ni[0] = min(ni[0], v[i][0]); ni[1] = max(ni[1], v[i][1]); ++i; }
    res.push_back(ni);
    while (i < n) res.push_back(v[i++]);
    return res;
}
```

### 11. Valid Anagram · Easy
**Statement:** Check whether two strings are anagrams.
**Key idea:** Count character frequencies and compare (single array of 26).
**Complexity:** Time O(n), Space O(1).
```cpp
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    array<int,26> c{};
    for (char ch : s) c[ch - 'a']++;
    for (char ch : t) if (--c[ch - 'a'] < 0) return false;
    return true;
}
```

### 12. Group Anagrams · Medium
**Statement:** Group strings that are anagrams of each other.
**Key idea:** Use the sorted string (or count signature) as a hash-map key.
**Complexity:** Time O(n·k log k), Space O(n·k).
```cpp
vector<vector<string>> groupAnagrams(vector<string>& v) {
    unordered_map<string, vector<string>> m;
    for (auto& s : v) { string k = s; sort(k.begin(), k.end()); m[k].push_back(s); }
    vector<vector<string>> res;
    for (auto& [k, g] : m) res.push_back(move(g));
    return res;
}
```

### 13. Longest Common Prefix · Easy
**Statement:** Find the longest common prefix among strings.
**Key idea:** Shrink a candidate prefix against each string.
**Complexity:** Time O(total chars), Space O(1).
```cpp
string longestCommonPrefix(vector<string>& v) {
    if (v.empty()) return "";
    string pre = v[0];
    for (auto& s : v)
        while (s.compare(0, pre.size(), pre) != 0) pre.pop_back();
    return pre;
}
```

### 14. Reverse String · Easy
**Statement:** Reverse a character array in place.
**Key idea:** Two pointers swapping inward.
**Complexity:** Time O(n), Space O(1).
```cpp
void reverseString(vector<char>& s) {
    int i = 0, j = s.size() - 1;
    while (i < j) swap(s[i++], s[j--]);
}
```

### 15. Valid Palindrome (alphanumeric) · Easy
**Statement:** Check if a string is a palindrome ignoring non-alphanumerics and case.
**Key idea:** Two pointers skipping non-alphanumerics, compare lowercased.
**Complexity:** Time O(n), Space O(1).
```cpp
bool isPalindrome(string s) {
    int i = 0, j = s.size() - 1;
    while (i < j) {
        if (!isalnum((unsigned char)s[i])) { ++i; continue; }
        if (!isalnum((unsigned char)s[j])) { --j; continue; }
        if (tolower((unsigned char)s[i++]) != tolower((unsigned char)s[j--])) return false;
    }
    return true;
}
```

### 16. Longest Palindromic Substring · Medium
**Statement:** Return the longest palindromic substring.
**Key idea:** Expand around each of the 2n-1 centers.
**Complexity:** Time O(n²), Space O(1).
```cpp
string longestPalindrome(string s) {
    int n = s.size(), start = 0, len = 0;
    auto expand = [&](int l, int r){ while (l >= 0 && r < n && s[l] == s[r]) { --l; ++r; }
        if (r - l - 1 > len) { len = r - l - 1; start = l + 1; } };
    for (int i = 0; i < n; ++i) { expand(i, i); expand(i, i + 1); }
    return s.substr(start, len);
}
```

### 17. String to Integer (atoi) · Medium
**Statement:** Convert a string to a 32-bit signed integer with clamping.
**Key idea:** Skip spaces, read sign, accumulate digits with overflow clamp.
**Complexity:** Time O(n), Space O(1).
```cpp
int myAtoi(string s) {
    int i = 0, n = s.size(); long res = 0; int sign = 1;
    while (i < n && s[i] == ' ') ++i;
    if (i < n && (s[i] == '+' || s[i] == '-')) sign = (s[i++] == '-') ? -1 : 1;
    while (i < n && isdigit((unsigned char)s[i])) {
        res = res * 10 + (s[i++] - '0');
        if (sign * res > INT_MAX) return INT_MAX;
        if (sign * res < INT_MIN) return INT_MIN;
    }
    return (int)(sign * res);
}
```

### 18. Find All Anagrams in a String · Medium
**Statement:** Return start indices of `p`'s anagrams in `s`.
**Key idea:** Fixed-size sliding window comparing frequency counts.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> findAnagrams(string s, string p) {
    vector<int> res; if (s.size() < p.size()) return res;
    array<int,26> need{}, win{};
    for (char c : p) need[c - 'a']++;
    for (int i = 0; i < (int)s.size(); ++i) {
        win[s[i] - 'a']++;
        if (i >= (int)p.size()) win[s[i - p.size()] - 'a']--;
        if (i >= (int)p.size() - 1 && win == need) res.push_back(i - p.size() + 1);
    }
    return res;
}
```

### 19. Maximum Product Subarray · Medium
**Statement:** Find the contiguous subarray with the largest product.
**Key idea:** Track running max and min (negatives flip) at each index.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxProduct(vector<int>& a) {
    int best = a[0], mx = a[0], mn = a[0];
    for (int i = 1; i < (int)a.size(); ++i) {
        if (a[i] < 0) swap(mx, mn);
        mx = max(a[i], mx * a[i]); mn = min(a[i], mn * a[i]);
        best = max(best, mx);
    }
    return best;
}
```

### 20. Find Minimum in Rotated Sorted Array · Medium
**Statement:** Find the minimum in a rotated ascending array (distinct).
**Key idea:** Binary search comparing mid to the right end.
**Complexity:** Time O(log n), Space O(1).
```cpp
int findMin(vector<int>& a) {
    int lo = 0, hi = a.size() - 1;
    while (lo < hi) { int mid = lo + (hi - lo) / 2;
        if (a[mid] > a[hi]) lo = mid + 1; else hi = mid; }
    return a[lo];
}
```

### 21. Search in Rotated Sorted Array · Medium
**Statement:** Search a target in a rotated sorted array.
**Key idea:** Binary search; one half is always sorted — decide which side to keep.
**Complexity:** Time O(log n), Space O(1).
```cpp
int search(vector<int>& a, int t) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) { int m = lo + (hi - lo) / 2;
        if (a[m] == t) return m;
        if (a[lo] <= a[m]) { if (a[lo] <= t && t < a[m]) hi = m - 1; else lo = m + 1; }
        else { if (a[m] < t && t <= a[hi]) lo = m + 1; else hi = m - 1; }
    }
    return -1;
}
```

### 22. Set Matrix Zeroes · Medium
**Statement:** If an element is 0, set its entire row and column to 0, in place.
**Key idea:** Use first row/column as markers; handle them separately.
**Complexity:** Time O(mn), Space O(1).
```cpp
void setZeroes(vector<vector<int>>& m) {
    int R = m.size(), C = m[0].size(); bool col0 = false;
    for (int i = 0; i < R; ++i) {
        if (m[i][0] == 0) col0 = true;
        for (int j = 1; j < C; ++j) if (m[i][j] == 0) m[i][0] = m[0][j] = 0;
    }
    for (int i = R - 1; i >= 0; --i) {
        for (int j = C - 1; j >= 1; --j) if (m[i][0] == 0 || m[0][j] == 0) m[i][j] = 0;
        if (col0) m[i][0] = 0;
    }
}
```

### 23. Spiral Matrix · Medium
**Statement:** Return all matrix elements in spiral order.
**Key idea:** Maintain top/bottom/left/right bounds, shrinking after each edge.
**Complexity:** Time O(mn), Space O(1) extra.
```cpp
vector<int> spiralOrder(vector<vector<int>>& m) {
    vector<int> r; if (m.empty()) return r;
    int top = 0, bot = m.size()-1, left = 0, right = m[0].size()-1;
    while (top <= bot && left <= right) {
        for (int j = left; j <= right; ++j) r.push_back(m[top][j]); ++top;
        for (int i = top; i <= bot; ++i) r.push_back(m[i][right]); --right;
        if (top <= bot) { for (int j = right; j >= left; --j) r.push_back(m[bot][j]); --bot; }
        if (left <= right) { for (int i = bot; i >= top; --i) r.push_back(m[i][left]); ++left; }
    }
    return r;
}
```

### 24. Rotate Image (90°) · Medium
**Statement:** Rotate an n×n matrix 90° clockwise in place.
**Key idea:** Transpose, then reverse each row.
**Complexity:** Time O(n²), Space O(1).
```cpp
void rotateImage(vector<vector<int>>& m) {
    int n = m.size();
    for (int i = 0; i < n; ++i) for (int j = i + 1; j < n; ++j) swap(m[i][j], m[j][i]);
    for (auto& row : m) reverse(row.begin(), row.end());
}
```

### 25. Majority Element (Boyer-Moore) · Easy
**Statement:** Find the element appearing more than n/2 times.
**Key idea:** Boyer-Moore voting: cancel out different elements.
**Complexity:** Time O(n), Space O(1).
```cpp
int majorityElement(vector<int>& a) {
    int cand = 0, cnt = 0;
    for (int x : a) { if (cnt == 0) cand = x; cnt += (x == cand) ? 1 : -1; }
    return cand;
}
```

### 26. First Missing Positive · Hard
**Statement:** Find the smallest missing positive integer in O(n) time, O(1) space.
**Key idea:** Index placement — put each value v in slot v-1, then scan.
**Complexity:** Time O(n), Space O(1).
```cpp
int firstMissingPositive(vector<int>& a) {
    int n = a.size();
    for (int i = 0; i < n; ++i)
        while (a[i] > 0 && a[i] <= n && a[a[i]-1] != a[i]) swap(a[i], a[a[i]-1]);
    for (int i = 0; i < n; ++i) if (a[i] != i + 1) return i + 1;
    return n + 1;
}
```

### 27. Trapping Rain Water · Hard
**Statement:** Compute trapped water given elevation heights.
**Key idea:** Two pointers with running left/right max; move the smaller side.
**Complexity:** Time O(n), Space O(1).
```cpp
int trap(vector<int>& h) {
    int l = 0, r = h.size() - 1, lm = 0, rm = 0, res = 0;
    while (l < r) {
        if (h[l] < h[r]) { lm = max(lm, h[l]); res += lm - h[l++]; }
        else { rm = max(rm, h[r]); res += rm - h[r--]; }
    }
    return res;
}
```

### 28. Container With Most Water · Medium
**Statement:** Find two lines forming a container holding the most water.
**Key idea:** Two pointers from the ends; move the shorter line inward.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxArea(vector<int>& h) {
    int l = 0, r = h.size() - 1, best = 0;
    while (l < r) {
        best = max(best, min(h[l], h[r]) * (r - l));
        if (h[l] < h[r]) ++l; else --r;
    }
    return best;
}
```

### 29. Next Permutation · Medium
**Statement:** Rearrange to the next lexicographically greater permutation in place.
**Key idea:** Find the first descending pivot from the right, swap with next-greater, reverse suffix.
**Complexity:** Time O(n), Space O(1).
```cpp
void nextPermutation(vector<int>& a) {
    int n = a.size(), i = n - 2;
    while (i >= 0 && a[i] >= a[i+1]) --i;
    if (i >= 0) { int j = n - 1; while (a[j] <= a[i]) --j; swap(a[i], a[j]); }
    reverse(a.begin() + i + 1, a.end());
}
```

### 30. Sort Colors (Dutch National Flag) · Medium
**Statement:** Sort an array of 0s, 1s, 2s in one pass.
**Key idea:** Three pointers partitioning into low/mid/high.
**Complexity:** Time O(n), Space O(1).
```cpp
void sortColors(vector<int>& a) {
    int lo = 0, mid = 0, hi = a.size() - 1;
    while (mid <= hi) {
        if (a[mid] == 0) swap(a[lo++], a[mid++]);
        else if (a[mid] == 1) ++mid;
        else swap(a[mid], a[hi--]);
    }
}
```

### 31. Longest Consecutive Sequence · Medium
**Statement:** Length of the longest run of consecutive integers (unsorted).
**Key idea:** Hash set; start counting only at sequence beginnings (`x-1` absent).
**Complexity:** Time O(n), Space O(n).
```cpp
int longestConsecutive(vector<int>& a) {
    unordered_set<int> s(a.begin(), a.end()); int best = 0;
    for (int x : s) if (!s.count(x - 1)) {
        int cur = x, len = 1;
        while (s.count(cur + 1)) { ++cur; ++len; }
        best = max(best, len);
    }
    return best;
}
```

### 32. Subarray Sum Equals K · Medium
**Statement:** Count subarrays summing to k.
**Key idea:** Prefix sums with a hash map of counts of `prefix - k`.
**Complexity:** Time O(n), Space O(n).
```cpp
int subarraySum(vector<int>& a, int k) {
    unordered_map<int,int> cnt{{0,1}}; int sum = 0, res = 0;
    for (int x : a) { sum += x; res += cnt[sum - k]; cnt[sum]++; }
    return res;
}
```

### 33. Pascal's Triangle · Easy
**Statement:** Generate the first numRows of Pascal's triangle.
**Key idea:** Each row builds from the previous with edge 1s.
**Complexity:** Time O(n²), Space O(n²).
```cpp
vector<vector<int>> generate(int numRows) {
    vector<vector<int>> t(numRows);
    for (int i = 0; i < numRows; ++i) {
        t[i].assign(i + 1, 1);
        for (int j = 1; j < i; ++j) t[i][j] = t[i-1][j-1] + t[i-1][j];
    }
    return t;
}
```

### 34. Plus One · Easy
**Statement:** Add one to a number represented as a digit array.
**Key idea:** Add from the last digit, propagate carry, prepend if needed.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> plusOne(vector<int>& d) {
    for (int i = d.size() - 1; i >= 0; --i) {
        if (d[i] < 9) { d[i]++; return d; }
        d[i] = 0;
    }
    d.insert(d.begin(), 1);
    return d;
}
```

### 35. Maximum Number of Consecutive Ones · Easy
**Statement:** Find the max run of consecutive 1s in a binary array.
**Key idea:** Running counter reset on 0.
**Complexity:** Time O(n), Space O(1).
```cpp
int findMaxConsecutiveOnes(vector<int>& a) {
    int cur = 0, best = 0;
    for (int x : a) { cur = x ? cur + 1 : 0; best = max(best, cur); }
    return best;
}
```

### 36. String Compression · Medium
**Statement:** Compress runs in place (e.g., `aabb`→`a2b2`), return new length.
**Key idea:** Read run lengths, write char then count digits.
**Complexity:** Time O(n), Space O(1).
```cpp
int compress(vector<char>& c) {
    int w = 0, i = 0, n = c.size();
    while (i < n) {
        char ch = c[i]; int cnt = 0;
        while (i < n && c[i] == ch) { ++i; ++cnt; }
        c[w++] = ch;
        if (cnt > 1) for (char d : to_string(cnt)) c[w++] = d;
    }
    return w;
}
```

### 37. Longest Substring Without Repeating Characters · Medium
**Statement:** Length of the longest substring with all distinct characters.
**Key idea:** Sliding window with last-seen index map; jump left pointer past repeats.
**Complexity:** Time O(n), Space O(1).
```cpp
int lengthOfLongestSubstring(string s) {
    vector<int> last(128, -1); int l = 0, best = 0;
    for (int r = 0; r < (int)s.size(); ++r) {
        if (last[s[r]] >= l) l = last[s[r]] + 1;
        last[s[r]] = r; best = max(best, r - l + 1);
    }
    return best;
}
```

### 38. Minimum Window Substring · Hard
**Statement:** Smallest window in `s` containing all characters of `t`.
**Key idea:** Sliding window counting required characters; contract when valid.
**Complexity:** Time O(n), Space O(1).
```cpp
string minWindow(string s, string t) {
    array<int,128> need{}; for (char c : t) need[c]++;
    int missing = t.size(), l = 0, bestLen = INT_MAX, bestL = 0;
    for (int r = 0; r < (int)s.size(); ++r) {
        if (need[s[r]]-- > 0) --missing;
        while (missing == 0) {
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestL = l; }
            if (++need[s[l++]] > 0) ++missing;
        }
    }
    return bestLen == INT_MAX ? "" : s.substr(bestL, bestLen);
}
```

### 39. Text Justification · Hard
**Statement:** Format words into lines of exactly `maxWidth`, fully justified.
**Key idea:** Greedily pack words per line, distribute spaces (extras to the left); last line left-justified.
**Complexity:** Time O(total chars), Space O(1) extra.
```cpp
vector<string> fullJustify(vector<string>& w, int maxWidth) {
    vector<string> res; int i = 0, n = w.size();
    while (i < n) {
        int j = i, len = 0;
        while (j < n && len + (int)w[j].size() + (j - i) <= maxWidth) len += w[j++].size();
        int gaps = j - i - 1; string line;
        if (j == n || gaps == 0) {
            for (int k = i; k < j; ++k) { line += w[k]; if (k + 1 < j) line += ' '; }
            line += string(maxWidth - line.size(), ' ');
        } else {
            int space = (maxWidth - len) / gaps, extra = (maxWidth - len) % gaps;
            for (int k = i; k < j; ++k) { line += w[k];
                if (k + 1 < j) line += string(space + (k - i < extra ? 1 : 0), ' '); }
        }
        res.push_back(line); i = j;
    }
    return res;
}
```

### 40. Longest Palindromic Substring via Manacher · Hard
**Statement:** Longest palindromic substring length in linear time.
**Key idea:** Manacher's algorithm using mirror positions and a right boundary.
**Complexity:** Time O(n), Space O(n).
```cpp
int manacher(const string& s) {
    string t = "^"; for (char c : s) { t += '#'; t += c; } t += "#$";
    int n = t.size(); vector<int> p(n, 0); int c = 0, r = 0, best = 0;
    for (int i = 1; i < n - 1; ++i) {
        if (i < r) p[i] = min(r - i, p[2*c - i]);
        while (t[i + p[i] + 1] == t[i - p[i] - 1]) ++p[i];
        if (i + p[i] > r) { c = i; r = i + p[i]; }
        best = max(best, p[i]);
    }
    return best; // length of longest palindrome
}
```

---

## Group 2 — Linked Lists (20 problems: 41–60)

### 41. Reverse a Linked List · Easy
**Statement:** Reverse a singly linked list.
**Key idea:** Iteratively rewire `next` with prev/curr pointers.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    while (head) { ListNode* nxt = head->next; head->next = prev; prev = head; head = nxt; }
    return prev;
}
```

### 42. Merge Two Sorted Lists · Easy
**Statement:** Merge two sorted lists into one sorted list.
**Key idea:** Dummy head; splice the smaller node each step.
**Complexity:** Time O(m+n), Space O(1).
```cpp
ListNode* mergeTwoLists(ListNode* a, ListNode* b) {
    ListNode dummy, *tail = &dummy;
    while (a && b) { if (a->val <= b->val) { tail->next = a; a = a->next; }
                     else { tail->next = b; b = b->next; } tail = tail->next; }
    tail->next = a ? a : b;
    return dummy.next;
}
```

### 43. Linked List Cycle Detection · Easy
**Statement:** Detect if a linked list has a cycle.
**Key idea:** Floyd's slow/fast pointers meeting implies a cycle.
**Complexity:** Time O(n), Space O(1).
```cpp
bool hasCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; if (slow == fast) return true; }
    return false;
}
```

### 44. Find Cycle Start · Medium
**Statement:** Return the node where the cycle begins, or null.
**Key idea:** After meeting, reset one pointer to head; advance both by 1 to the entry.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next;
        if (slow == fast) { ListNode* p = head; while (p != slow) { p = p->next; slow = slow->next; } return p; } }
    return nullptr;
}
```

### 45. Remove Nth Node From End · Medium
**Statement:** Remove the n-th node from the end in one pass.
**Key idea:** Two pointers n apart; advance until the lead hits the end.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0, head), *fast = &dummy, *slow = &dummy;
    while (n--) fast = fast->next;
    while (fast->next) { fast = fast->next; slow = slow->next; }
    slow->next = slow->next->next;
    return dummy.next;
}
```

### 46. Middle of the Linked List · Easy
**Statement:** Return the middle node (second of two if even).
**Key idea:** Slow/fast pointers; slow lands on the middle.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    return slow;
}
```

### 47. Palindrome Linked List · Easy
**Statement:** Check whether a linked list is a palindrome.
**Key idea:** Find middle, reverse second half, compare.
**Complexity:** Time O(n), Space O(1).
```cpp
bool isPalindromeList(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    ListNode* prev = nullptr;
    while (slow) { ListNode* nxt = slow->next; slow->next = prev; prev = slow; slow = nxt; }
    while (prev) { if (prev->val != head->val) return false; prev = prev->next; head = head->next; }
    return true;
}
```

### 48. Intersection of Two Linked Lists · Easy
**Statement:** Find the node where two lists merge.
**Key idea:** Two pointers switching heads equalize traversed lengths.
**Complexity:** Time O(m+n), Space O(1).
```cpp
ListNode* getIntersectionNode(ListNode* a, ListNode* b) {
    ListNode *pa = a, *pb = b;
    while (pa != pb) { pa = pa ? pa->next : b; pb = pb ? pb->next : a; }
    return pa;
}
```

### 49. Add Two Numbers · Medium
**Statement:** Add two numbers stored as reversed digit lists.
**Key idea:** Traverse both, sum with carry, build result nodes.
**Complexity:** Time O(max(m,n)), Space O(max(m,n)).
```cpp
ListNode* addTwoNumbers(ListNode* a, ListNode* b) {
    ListNode dummy, *t = &dummy; int carry = 0;
    while (a || b || carry) {
        int s = carry + (a ? a->val : 0) + (b ? b->val : 0);
        carry = s / 10; t->next = new ListNode(s % 10); t = t->next;
        if (a) a = a->next; if (b) b = b->next;
    }
    return dummy.next;
}
```

### 50. Remove Duplicates from Sorted List · Easy
**Statement:** Remove duplicates so each value appears once.
**Key idea:** Skip nodes equal to the current.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* deleteDuplicates(ListNode* head) {
    ListNode* cur = head;
    while (cur && cur->next) { if (cur->val == cur->next->val) cur->next = cur->next->next; else cur = cur->next; }
    return head;
}
```

### 51. Remove Duplicates from Sorted List II · Medium
**Statement:** Remove all nodes that have duplicates, leaving distinct values only.
**Key idea:** Dummy head; skip whole runs of equal values.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* deleteDuplicatesII(ListNode* head) {
    ListNode dummy(0, head), *prev = &dummy;
    while (head) {
        if (head->next && head->val == head->next->val) {
            while (head->next && head->val == head->next->val) head = head->next;
            prev->next = head->next;
        } else prev = prev->next;
        head = head->next;
    }
    return dummy.next;
}
```

### 52. Odd Even Linked List · Medium
**Statement:** Group nodes at odd indices before even indices.
**Key idea:** Weave two chains (odd/even), then link them.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* oddEvenList(ListNode* head) {
    if (!head) return head;
    ListNode *odd = head, *even = head->next, *evenHead = even;
    while (even && even->next) { odd->next = even->next; odd = odd->next;
        even->next = odd->next; even = even->next; }
    odd->next = evenHead;
    return head;
}
```

### 53. Reorder List · Medium
**Statement:** Reorder L0→Ln→L1→Ln-1→… in place.
**Key idea:** Split at middle, reverse second half, merge alternately.
**Complexity:** Time O(n), Space O(1).
```cpp
void reorderList(ListNode* head) {
    if (!head || !head->next) return;
    ListNode *slow = head, *fast = head;
    while (fast->next && fast->next->next) { slow = slow->next; fast = fast->next->next; }
    ListNode *second = slow->next, *prev = nullptr; slow->next = nullptr;
    while (second) { ListNode* n = second->next; second->next = prev; prev = second; second = n; }
    ListNode* first = head;
    while (prev) { ListNode* n1 = first->next, *n2 = prev->next;
        first->next = prev; prev->next = n1; first = n1; prev = n2; }
}
```

### 54. Swap Nodes in Pairs · Medium
**Statement:** Swap every two adjacent nodes.
**Key idea:** Dummy head; relink pairs iteratively.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* swapPairs(ListNode* head) {
    ListNode dummy(0, head), *prev = &dummy;
    while (prev->next && prev->next->next) {
        ListNode *a = prev->next, *b = a->next;
        a->next = b->next; b->next = a; prev->next = b; prev = a;
    }
    return dummy.next;
}
```

### 55. Rotate List · Medium
**Statement:** Rotate the list to the right by k places.
**Key idea:** Make it circular, find new tail at `len - k%len`, break.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* rotateRight(ListNode* head, int k) {
    if (!head || !head->next || k == 0) return head;
    int len = 1; ListNode* tail = head;
    while (tail->next) { tail = tail->next; ++len; }
    k %= len; if (k == 0) return head;
    tail->next = head;
    ListNode* newTail = head;
    for (int i = 0; i < len - k - 1; ++i) newTail = newTail->next;
    ListNode* newHead = newTail->next; newTail->next = nullptr;
    return newHead;
}
```

### 56. Copy List with Random Pointer · Medium
**Statement:** Deep-copy a list where each node has a random pointer.
**Key idea:** Interleave cloned nodes, set randoms, then split.
**Complexity:** Time O(n), Space O(1) extra.
```cpp
struct RNode { int val; RNode* next; RNode* random; RNode(int v):val(v),next(nullptr),random(nullptr){} };
RNode* copyRandomList(RNode* head) {
    if (!head) return nullptr;
    for (RNode* c = head; c; c = c->next->next) { RNode* cp = new RNode(c->val); cp->next = c->next; c->next = cp; }
    for (RNode* c = head; c; c = c->next->next) if (c->random) c->next->random = c->random->next;
    RNode dummy(0), *t = &dummy;
    for (RNode* c = head; c; c = c->next) { t->next = c->next; t = t->next; c->next = c->next->next; }
    return dummy.next;
}
```

### 57. Merge k Sorted Lists · Hard
**Statement:** Merge k sorted lists into one.
**Key idea:** Min-heap of list heads; pop smallest, push its next.
**Complexity:** Time O(N log k), Space O(k).
```cpp
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b){ return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> pq(cmp);
    for (auto l : lists) if (l) pq.push(l);
    ListNode dummy, *t = &dummy;
    while (!pq.empty()) { ListNode* n = pq.top(); pq.pop(); t->next = n; t = n; if (n->next) pq.push(n->next); }
    return dummy.next;
}
```

### 58. Reverse Nodes in k-Group · Hard
**Statement:** Reverse nodes in groups of k.
**Key idea:** Reverse each full group; leave the remainder as is.
**Complexity:** Time O(n), Space O(1).
```cpp
ListNode* reverseKGroup(ListNode* head, int k) {
    ListNode* node = head; for (int i = 0; i < k; ++i) { if (!node) return head; node = node->next; }
    ListNode* prev = reverseKGroup(node, k); // reversed tail
    ListNode* cur = head;
    for (int i = 0; i < k; ++i) { ListNode* nxt = cur->next; cur->next = prev; prev = cur; cur = nxt; }
    return prev;
}
```

### 59. Sort List (merge sort) · Medium
**Statement:** Sort a linked list in O(n log n).
**Key idea:** Split at middle, recursively sort, merge.
**Complexity:** Time O(n log n), Space O(log n) stack.
```cpp
ListNode* sortList(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode *slow = head, *fast = head->next;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next; }
    ListNode* mid = slow->next; slow->next = nullptr;
    ListNode* l = sortList(head); ListNode* r = sortList(mid);
    return mergeTwoLists(l, r); // from #42
}
```

### 60. LRU Cache (list + map) · Medium
**Statement:** Design an LRU cache with O(1) get/put (linked-list based).
**Key idea:** `std::list` for recency + hash map from key to list iterator.
**Complexity:** Time O(1) per op, Space O(capacity).
```cpp
class LRUCache {
    int cap; list<pair<int,int>> lru; // front = most recent
    unordered_map<int, list<pair<int,int>>::iterator> mp;
public:
    LRUCache(int c): cap(c) {}
    int get(int key) {
        auto it = mp.find(key); if (it == mp.end()) return -1;
        lru.splice(lru.begin(), lru, it->second);
        return it->second->second;
    }
    void put(int key, int val) {
        auto it = mp.find(key);
        if (it != mp.end()) { it->second->second = val; lru.splice(lru.begin(), lru, it->second); return; }
        if ((int)lru.size() == cap) { mp.erase(lru.back().first); lru.pop_back(); }
        lru.emplace_front(key, val); mp[key] = lru.begin();
    }
};
```

---

## Group 3 — Stacks & Queues (18 problems: 61–78)

### 61. Valid Parentheses · Easy
**Statement:** Check if brackets are balanced and correctly nested.
**Key idea:** Push openings; on a closing, the stack top must match.
**Complexity:** Time O(n), Space O(n).
```cpp
bool isValid(string s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.empty()) return false;
            char t = st.top(); st.pop();
            if ((c == ')' && t != '(') || (c == ']' && t != '[') || (c == '}' && t != '{')) return false;
        }
    }
    return st.empty();
}
```

### 62. Min Stack · Medium
**Statement:** Stack with O(1) push/pop/top and getMin.
**Key idea:** Store each element paired with the running minimum.
**Complexity:** Time O(1) per op, Space O(n).
```cpp
class MinStack {
    stack<pair<int,int>> st; // {val, min}
public:
    void push(int x) { int m = st.empty() ? x : min(x, st.top().second); st.push({x, m}); }
    void pop() { st.pop(); }
    int top() { return st.top().first; }
    int getMin() { return st.top().second; }
};
```

### 63. Evaluate Reverse Polish Notation · Medium
**Statement:** Evaluate an RPN (postfix) expression.
**Key idea:** Push operands; on an operator, pop two and apply.
**Complexity:** Time O(n), Space O(n).
```cpp
int evalRPN(vector<string>& tok) {
    stack<long> st;
    for (auto& t : tok) {
        if (t == "+" || t == "-" || t == "*" || t == "/") {
            long b = st.top(); st.pop(); long a = st.top(); st.pop();
            st.push(t=="+"?a+b : t=="-"?a-b : t=="*"?a*b : a/b);
        } else st.push(stol(t));
    }
    return st.top();
}
```

### 64. Daily Temperatures · Medium
**Statement:** For each day, days until a warmer temperature.
**Key idea:** Monotonic decreasing stack of indices; resolve on a warmer day.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> dailyTemperatures(vector<int>& t) {
    vector<int> res(t.size(), 0); stack<int> st;
    for (int i = 0; i < (int)t.size(); ++i) {
        while (!st.empty() && t[i] > t[st.top()]) { res[st.top()] = i - st.top(); st.pop(); }
        st.push(i);
    }
    return res;
}
```

### 65. Next Greater Element · Easy
**Statement:** For each element, find the next greater element to its right.
**Key idea:** Monotonic stack scanning right to left.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> nextGreater(vector<int>& a) {
    int n = a.size(); vector<int> res(n, -1); stack<int> st;
    for (int i = n - 1; i >= 0; --i) {
        while (!st.empty() && st.top() <= a[i]) st.pop();
        if (!st.empty()) res[i] = st.top();
        st.push(a[i]);
    }
    return res;
}
```

### 66. Largest Rectangle in Histogram · Hard
**Statement:** Largest rectangle area in a histogram.
**Key idea:** Monotonic increasing stack; pop to compute areas with correct widths.
**Complexity:** Time O(n), Space O(n).
```cpp
int largestRectangleArea(vector<int>& h) {
    h.push_back(0); stack<int> st; int best = 0;
    for (int i = 0; i < (int)h.size(); ++i) {
        while (!st.empty() && h[i] < h[st.top()]) {
            int height = h[st.top()]; st.pop();
            int width = st.empty() ? i : i - st.top() - 1;
            best = max(best, height * width);
        }
        st.push(i);
    }
    return best;
}
```

### 67. Implement Queue using Stacks · Easy
**Statement:** Implement a FIFO queue using two stacks.
**Key idea:** Amortize by moving from an input stack to an output stack lazily.
**Complexity:** Amortized O(1) per op, Space O(n).
```cpp
class MyQueue {
    stack<int> in, out;
    void shift() { if (out.empty()) while (!in.empty()) { out.push(in.top()); in.pop(); } }
public:
    void push(int x) { in.push(x); }
    int pop() { shift(); int v = out.top(); out.pop(); return v; }
    int peek() { shift(); return out.top(); }
    bool empty() { return in.empty() && out.empty(); }
};
```

### 68. Implement Stack using Queues · Easy
**Statement:** Implement a LIFO stack using queues.
**Key idea:** On push, rotate the queue so the new element is at the front.
**Complexity:** push O(n), others O(1), Space O(n).
```cpp
class MyStack {
    queue<int> q;
public:
    void push(int x) { q.push(x); for (int i = 1; i < (int)q.size(); ++i) { q.push(q.front()); q.pop(); } }
    int pop() { int v = q.front(); q.pop(); return v; }
    int top() { return q.front(); }
    bool empty() { return q.empty(); }
};
```

### 69. Decode String · Medium
**Statement:** Decode strings like `3[a2[c]]` → `accaccacc`.
**Key idea:** Two stacks for counts and partial strings; build on `]`.
**Complexity:** Time O(output), Space O(n).
```cpp
string decodeString(string s) {
    stack<int> nums; stack<string> strs; string cur; int num = 0;
    for (char c : s) {
        if (isdigit(c)) num = num * 10 + (c - '0');
        else if (c == '[') { nums.push(num); strs.push(cur); cur.clear(); num = 0; }
        else if (c == ']') { string tmp = cur; cur = strs.top(); strs.pop();
            int k = nums.top(); nums.pop(); while (k--) cur += tmp; }
        else cur += c;
    }
    return cur;
}
```

### 70. Asteroid Collision · Medium
**Statement:** Simulate asteroid collisions (sign = direction).
**Key idea:** Stack; a right-mover collides with incoming left-movers.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> asteroidCollision(vector<int>& a) {
    vector<int> st;
    for (int x : a) {
        bool alive = true;
        while (alive && x < 0 && !st.empty() && st.back() > 0) {
            if (st.back() < -x) st.pop_back();
            else if (st.back() == -x) { st.pop_back(); alive = false; }
            else alive = false;
        }
        if (alive) st.push_back(x);
    }
    return st;
}
```

### 71. Simplify Path · Medium
**Statement:** Simplify a Unix-style absolute path.
**Key idea:** Split by `/`; use a stack, handling `.` and `..`.
**Complexity:** Time O(n), Space O(n).
```cpp
string simplifyPath(string path) {
    vector<string> st; stringstream ss(path); string tok;
    while (getline(ss, tok, '/')) {
        if (tok == "" || tok == ".") continue;
        if (tok == "..") { if (!st.empty()) st.pop_back(); }
        else st.push_back(tok);
    }
    string res; for (auto& d : st) res += "/" + d;
    return res.empty() ? "/" : res;
}
```

### 72. Sliding Window Maximum · Hard
**Statement:** Maximum of each sliding window of size k.
**Key idea:** Monotonic decreasing deque of indices.
**Complexity:** Time O(n), Space O(k).
```cpp
vector<int> maxSlidingWindow(vector<int>& a, int k) {
    deque<int> dq; vector<int> res;
    for (int i = 0; i < (int)a.size(); ++i) {
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();
        dq.push_back(i);
        if (dq.front() == i - k) dq.pop_front();
        if (i >= k - 1) res.push_back(a[dq.front()]);
    }
    return res;
}
```

### 73. Trapping Rain Water (stack) · Hard
**Statement:** Trapped water using a monotonic stack.
**Key idea:** Stack of decreasing bars; on a taller bar, fill the bounded basin.
**Complexity:** Time O(n), Space O(n).
```cpp
int trapStack(vector<int>& h) {
    stack<int> st; int res = 0;
    for (int i = 0; i < (int)h.size(); ++i) {
        while (!st.empty() && h[i] > h[st.top()]) {
            int bottom = st.top(); st.pop();
            if (st.empty()) break;
            int width = i - st.top() - 1;
            res += width * (min(h[i], h[st.top()]) - h[bottom]);
        }
        st.push(i);
    }
    return res;
}
```

### 74. Remove All Adjacent Duplicates · Easy
**Statement:** Repeatedly remove adjacent equal pairs.
**Key idea:** Stack (or output string) canceling equal top.
**Complexity:** Time O(n), Space O(n).
```cpp
string removeDuplicatesAdj(string s) {
    string st;
    for (char c : s) { if (!st.empty() && st.back() == c) st.pop_back(); else st.push_back(c); }
    return st;
}
```

### 75. Basic Calculator (+ - parentheses) · Hard
**Statement:** Evaluate an expression with +, -, and parentheses.
**Key idea:** Track running result and sign; stack saves state at `(`.
**Complexity:** Time O(n), Space O(n).
```cpp
int calculate(string s) {
    stack<int> st; int res = 0, num = 0, sign = 1;
    for (char c : s) {
        if (isdigit(c)) num = num * 10 + (c - '0');
        else if (c == '+') { res += sign * num; num = 0; sign = 1; }
        else if (c == '-') { res += sign * num; num = 0; sign = -1; }
        else if (c == '(') { st.push(res); st.push(sign); res = 0; sign = 1; }
        else if (c == ')') { res += sign * num; num = 0; res *= st.top(); st.pop(); res += st.top(); st.pop(); }
    }
    return res + sign * num;
}
```

### 76. Design Circular Queue · Medium
**Statement:** Implement a fixed-size circular queue.
**Key idea:** Array with head index and count (or head/tail modular).
**Complexity:** Time O(1) per op, Space O(k).
```cpp
class MyCircularQueue {
    vector<int> buf; int head = 0, cnt = 0, cap;
public:
    MyCircularQueue(int k): buf(k), cap(k) {}
    bool enQueue(int v) { if (cnt == cap) return false; buf[(head + cnt) % cap] = v; ++cnt; return true; }
    bool deQueue() { if (cnt == 0) return false; head = (head + 1) % cap; --cnt; return true; }
    int Front() { return cnt ? buf[head] : -1; }
    int Rear() { return cnt ? buf[(head + cnt - 1) % cap] : -1; }
    bool isEmpty() { return cnt == 0; }
    bool isFull() { return cnt == cap; }
};
```

### 77. Online Stock Span · Medium
**Statement:** Span = consecutive prior days with price ≤ today's.
**Key idea:** Monotonic stack of (price, span), merging spans on pop.
**Complexity:** Amortized O(1) per call, Space O(n).
```cpp
class StockSpanner {
    stack<pair<int,int>> st; // {price, span}
public:
    int next(int price) {
        int span = 1;
        while (!st.empty() && st.top().first <= price) { span += st.top().second; st.pop(); }
        st.push({price, span});
        return span;
    }
};
```

### 78. Maximal Rectangle · Hard
**Statement:** Largest all-1s rectangle in a binary matrix.
**Key idea:** Build per-row histograms; apply largest-rectangle-in-histogram.
**Complexity:** Time O(mn), Space O(n).
```cpp
int maximalRectangle(vector<vector<char>>& mat) {
    if (mat.empty()) return 0;
    vector<int> h(mat[0].size(), 0); int best = 0;
    for (auto& row : mat) {
        for (int j = 0; j < (int)row.size(); ++j) h[j] = row[j] == '1' ? h[j] + 1 : 0;
        vector<int> hh = h; best = max(best, largestRectangleArea(hh)); // from #66
    }
    return best;
}
```

---

## Group 4 — Trees (28 problems: 79–106)

### 79. Maximum Depth of Binary Tree · Easy
**Statement:** Find the height of a binary tree.
**Key idea:** Recurse: `1 + max(left, right)`.
**Complexity:** Time O(n), Space O(h).
```cpp
int maxDepth(TreeNode* r) { return r ? 1 + max(maxDepth(r->left), maxDepth(r->right)) : 0; }
```

### 80. Same Tree · Easy
**Statement:** Check if two trees are identical.
**Key idea:** Compare nodes recursively.
**Complexity:** Time O(n), Space O(h).
```cpp
bool isSameTree(TreeNode* a, TreeNode* b) {
    if (!a || !b) return a == b;
    return a->val == b->val && isSameTree(a->left, b->left) && isSameTree(a->right, b->right);
}
```

### 81. Invert Binary Tree · Easy
**Statement:** Mirror a binary tree.
**Key idea:** Swap children recursively.
**Complexity:** Time O(n), Space O(h).
```cpp
TreeNode* invertTree(TreeNode* r) {
    if (!r) return nullptr;
    swap(r->left, r->right); invertTree(r->left); invertTree(r->right);
    return r;
}
```

### 82. Symmetric Tree · Easy
**Statement:** Check if a tree is a mirror of itself.
**Key idea:** Compare left subtree with the mirror of the right.
**Complexity:** Time O(n), Space O(h).
```cpp
bool mirror(TreeNode* a, TreeNode* b) {
    if (!a || !b) return a == b;
    return a->val == b->val && mirror(a->left, b->right) && mirror(a->right, b->left);
}
bool isSymmetric(TreeNode* r) { return !r || mirror(r->left, r->right); }
```

### 83. Balanced Binary Tree · Easy
**Statement:** Check if the tree is height-balanced.
**Key idea:** Post-order returning height, or -1 if unbalanced.
**Complexity:** Time O(n), Space O(h).
```cpp
int height(TreeNode* r) {
    if (!r) return 0;
    int l = height(r->left); if (l < 0) return -1;
    int rr = height(r->right); if (rr < 0) return -1;
    return abs(l - rr) > 1 ? -1 : 1 + max(l, rr);
}
bool isBalanced(TreeNode* r) { return height(r) >= 0; }
```

### 84. Diameter of Binary Tree · Easy
**Statement:** Longest path (in edges) between any two nodes.
**Key idea:** At each node, `left height + right height`; track global max.
**Complexity:** Time O(n), Space O(h).
```cpp
int diameterOfBinaryTree(TreeNode* r) {
    int best = 0;
    function<int(TreeNode*)> dfs = [&](TreeNode* n) -> int {
        if (!n) return 0;
        int l = dfs(n->left), rr = dfs(n->right);
        best = max(best, l + rr);
        return 1 + max(l, rr);
    };
    dfs(r); return best;
}
```

### 85. Binary Tree Level Order Traversal · Medium
**Statement:** Return node values level by level.
**Key idea:** BFS with a queue, processing one level per outer iteration.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<vector<int>> levelOrder(TreeNode* r) {
    vector<vector<int>> res; if (!r) return res;
    queue<TreeNode*> q; q.push(r);
    while (!q.empty()) {
        int sz = q.size(); vector<int> lvl;
        while (sz--) { TreeNode* n = q.front(); q.pop(); lvl.push_back(n->val);
            if (n->left) q.push(n->left); if (n->right) q.push(n->right); }
        res.push_back(move(lvl));
    }
    return res;
}
```

### 86. Zigzag Level Order Traversal · Medium
**Statement:** Level order alternating left-to-right and right-to-left.
**Key idea:** BFS with a direction flag reversing each level.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<vector<int>> zigzagLevelOrder(TreeNode* r) {
    vector<vector<int>> res; if (!r) return res;
    queue<TreeNode*> q; q.push(r); bool ltr = true;
    while (!q.empty()) {
        int sz = q.size(); vector<int> lvl(sz);
        for (int i = 0; i < sz; ++i) { TreeNode* n = q.front(); q.pop();
            lvl[ltr ? i : sz - 1 - i] = n->val;
            if (n->left) q.push(n->left); if (n->right) q.push(n->right); }
        res.push_back(move(lvl)); ltr = !ltr;
    }
    return res;
}
```

### 87. Validate BST · Medium
**Statement:** Check if a tree is a valid binary search tree.
**Key idea:** Recurse with allowed (min, max) range.
**Complexity:** Time O(n), Space O(h).
```cpp
bool valid(TreeNode* r, long lo, long hi) {
    if (!r) return true;
    return lo < r->val && r->val < hi && valid(r->left, lo, r->val) && valid(r->right, r->val, hi);
}
bool isValidBST(TreeNode* r) { return valid(r, LONG_MIN, LONG_MAX); }
```

### 88. Lowest Common Ancestor of BST · Medium
**Statement:** Find LCA of two nodes in a BST.
**Key idea:** Walk down; if both smaller go left, both larger go right, else split.
**Complexity:** Time O(h), Space O(1).
```cpp
TreeNode* lcaBST(TreeNode* r, TreeNode* p, TreeNode* q) {
    while (r) {
        if (p->val < r->val && q->val < r->val) r = r->left;
        else if (p->val > r->val && q->val > r->val) r = r->right;
        else return r;
    }
    return nullptr;
}
```

### 89. Lowest Common Ancestor of Binary Tree · Medium
**Statement:** Find LCA in a general binary tree.
**Key idea:** Recurse; the node where p and q appear in different subtrees is the LCA.
**Complexity:** Time O(n), Space O(h).
```cpp
TreeNode* lca(TreeNode* r, TreeNode* p, TreeNode* q) {
    if (!r || r == p || r == q) return r;
    TreeNode* l = lca(r->left, p, q); TreeNode* rr = lca(r->right, p, q);
    if (l && rr) return r;
    return l ? l : rr;
}
```

### 90. Binary Tree Inorder Traversal (iterative) · Easy
**Statement:** Return inorder traversal without recursion.
**Key idea:** Stack; push left spine, visit, go right.
**Complexity:** Time O(n), Space O(h).
```cpp
vector<int> inorderTraversal(TreeNode* r) {
    vector<int> res; stack<TreeNode*> st; TreeNode* cur = r;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }
        cur = st.top(); st.pop(); res.push_back(cur->val); cur = cur->right;
    }
    return res;
}
```

### 91. Construct Tree from Preorder & Inorder · Medium
**Statement:** Rebuild a binary tree from preorder and inorder arrays.
**Key idea:** Preorder gives roots; inorder index splits left/right subtrees.
**Complexity:** Time O(n), Space O(n).
```cpp
TreeNode* buildTree(vector<int>& pre, vector<int>& in) {
    unordered_map<int,int> pos; for (int i = 0; i < (int)in.size(); ++i) pos[in[i]] = i;
    int idx = 0;
    function<TreeNode*(int,int)> build = [&](int l, int r) -> TreeNode* {
        if (l > r) return nullptr;
        TreeNode* root = new TreeNode(pre[idx++]);
        int m = pos[root->val];
        root->left = build(l, m - 1); root->right = build(m + 1, r);
        return root;
    };
    return build(0, in.size() - 1);
}
```

### 92. Path Sum · Easy
**Statement:** Does a root-to-leaf path sum to target?
**Key idea:** Recurse subtracting node values; check leaf.
**Complexity:** Time O(n), Space O(h).
```cpp
bool hasPathSum(TreeNode* r, int target) {
    if (!r) return false;
    if (!r->left && !r->right) return target == r->val;
    return hasPathSum(r->left, target - r->val) || hasPathSum(r->right, target - r->val);
}
```

### 93. Path Sum II · Medium
**Statement:** Return all root-to-leaf paths summing to target.
**Key idea:** DFS with backtracking on the path vector.
**Complexity:** Time O(n²), Space O(h).
```cpp
vector<vector<int>> pathSum(TreeNode* r, int target) {
    vector<vector<int>> res; vector<int> path;
    function<void(TreeNode*,int)> dfs = [&](TreeNode* n, int rem) {
        if (!n) return;
        path.push_back(n->val); rem -= n->val;
        if (!n->left && !n->right && rem == 0) res.push_back(path);
        dfs(n->left, rem); dfs(n->right, rem);
        path.pop_back();
    };
    dfs(r, target); return res;
}
```

### 94. Binary Tree Maximum Path Sum · Hard
**Statement:** Maximum path sum between any two nodes.
**Key idea:** Return best downward gain; update global with left+right+node.
**Complexity:** Time O(n), Space O(h).
```cpp
int maxPathSum(TreeNode* r) {
    int best = INT_MIN;
    function<int(TreeNode*)> gain = [&](TreeNode* n) -> int {
        if (!n) return 0;
        int l = max(0, gain(n->left)), rr = max(0, gain(n->right));
        best = max(best, n->val + l + rr);
        return n->val + max(l, rr);
    };
    gain(r); return best;
}
```

### 95. Serialize and Deserialize Binary Tree · Hard
**Statement:** Encode a tree to a string and back.
**Key idea:** Preorder with null markers; parse in the same order.
**Complexity:** Time O(n), Space O(n).
```cpp
string serialize(TreeNode* r) {
    string s; function<void(TreeNode*)> dfs = [&](TreeNode* n) {
        if (!n) { s += "# "; return; }
        s += to_string(n->val) + " "; dfs(n->left); dfs(n->right);
    }; dfs(r); return s;
}
TreeNode* deserialize(string data) {
    stringstream ss(data); string t;
    function<TreeNode*()> build = [&]() -> TreeNode* {
        if (!(ss >> t) || t == "#") return nullptr;
        TreeNode* n = new TreeNode(stoi(t)); n->left = build(); n->right = build(); return n;
    }; return build();
}
```

### 96. Right Side View · Medium
**Statement:** Return values visible from the right side.
**Key idea:** BFS taking the last node of each level.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> rightSideView(TreeNode* r) {
    vector<int> res; if (!r) return res;
    queue<TreeNode*> q; q.push(r);
    while (!q.empty()) { int sz = q.size();
        for (int i = 0; i < sz; ++i) { TreeNode* n = q.front(); q.pop();
            if (i == sz - 1) res.push_back(n->val);
            if (n->left) q.push(n->left); if (n->right) q.push(n->right); } }
    return res;
}
```

### 97. Count Complete Tree Nodes · Medium
**Statement:** Count nodes in a complete binary tree faster than O(n).
**Key idea:** Compare left/right heights; full subtrees counted by formula.
**Complexity:** Time O(log²n), Space O(log n).
```cpp
int countNodes(TreeNode* r) {
    if (!r) return 0;
    int lh = 0, rh = 0; TreeNode *l = r, *rr = r;
    while (l) { ++lh; l = l->left; }
    while (rr) { ++rh; rr = rr->right; }
    if (lh == rh) return (1 << lh) - 1;
    return 1 + countNodes(r->left) + countNodes(r->right);
}
```

### 98. Kth Smallest in BST · Medium
**Statement:** Find the k-th smallest value in a BST.
**Key idea:** Inorder traversal yields sorted order; stop at k.
**Complexity:** Time O(h+k), Space O(h).
```cpp
int kthSmallest(TreeNode* r, int k) {
    stack<TreeNode*> st; TreeNode* cur = r;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }
        cur = st.top(); st.pop();
        if (--k == 0) return cur->val;
        cur = cur->right;
    }
    return -1;
}
```

### 99. Flatten Binary Tree to Linked List · Medium
**Statement:** Flatten the tree to a right-skewed list in preorder.
**Key idea:** Morris-like: attach left subtree between node and right.
**Complexity:** Time O(n), Space O(1).
```cpp
void flatten(TreeNode* r) {
    TreeNode* cur = r;
    while (cur) {
        if (cur->left) {
            TreeNode* p = cur->left; while (p->right) p = p->right;
            p->right = cur->right; cur->right = cur->left; cur->left = nullptr;
        }
        cur = cur->right;
    }
}
```

### 100. Populate Next Right Pointers · Medium
**Statement:** Connect each node to its next right node (perfect tree).
**Key idea:** Use established next pointers to link the level below.
**Complexity:** Time O(n), Space O(1).
```cpp
struct Node { int val; Node *left, *right, *next; };
Node* connect(Node* root) {
    Node* leftmost = root;
    while (leftmost && leftmost->left) {
        for (Node* head = leftmost; head; head = head->next) {
            head->left->next = head->right;
            if (head->next) head->right->next = head->next->left;
        }
        leftmost = leftmost->left;
    }
    return root;
}
```

### 101. Convert Sorted Array to BST · Easy
**Statement:** Build a height-balanced BST from a sorted array.
**Key idea:** Recursively pick the middle as the root.
**Complexity:** Time O(n), Space O(log n).
```cpp
TreeNode* sortedArrayToBST(vector<int>& a) {
    function<TreeNode*(int,int)> build = [&](int l, int r) -> TreeNode* {
        if (l > r) return nullptr;
        int m = l + (r - l) / 2;
        TreeNode* n = new TreeNode(a[m]);
        n->left = build(l, m - 1); n->right = build(m + 1, r);
        return n;
    };
    return build(0, a.size() - 1);
}
```

### 102. Sum of Left Leaves · Easy
**Statement:** Sum values of all left leaves.
**Key idea:** DFS flagging whether a node is a left child.
**Complexity:** Time O(n), Space O(h).
```cpp
int sumOfLeftLeaves(TreeNode* r, bool isLeft = false) {
    if (!r) return 0;
    if (!r->left && !r->right) return isLeft ? r->val : 0;
    return sumOfLeftLeaves(r->left, true) + sumOfLeftLeaves(r->right, false);
}
```

### 103. Lowest Common Ancestor with Parent Pointers · Medium
**Statement:** Find LCA when nodes have parent pointers.
**Key idea:** Two-pointer switch like linked-list intersection along parents.
**Complexity:** Time O(h), Space O(1).
```cpp
struct PNode { int val; PNode *parent; };
PNode* lcaParent(PNode* p, PNode* q) {
    PNode *a = p, *b = q;
    while (a != b) { a = a ? a->parent : q; b = b ? b->parent : p; }
    return a;
}
```

### 104. Vertical Order Traversal · Hard
**Statement:** Return nodes grouped by column (ties by row then value).
**Key idea:** BFS/DFS with (col,row) coordinates; sort into columns.
**Complexity:** Time O(n log n), Space O(n).
```cpp
vector<vector<int>> verticalTraversal(TreeNode* r) {
    map<int, vector<pair<int,int>>> cols; // col -> (row, val)
    function<void(TreeNode*,int,int)> dfs = [&](TreeNode* n, int row, int col) {
        if (!n) return;
        cols[col].push_back({row, n->val});
        dfs(n->left, row + 1, col - 1); dfs(n->right, row + 1, col + 1);
    };
    dfs(r, 0, 0);
    vector<vector<int>> res;
    for (auto& [c, v] : cols) { sort(v.begin(), v.end()); vector<int> col;
        for (auto& [row, val] : v) col.push_back(val); res.push_back(move(col)); }
    return res;
}
```

### 105. Binary Tree Cameras · Hard
**Statement:** Minimum cameras to monitor all nodes (each covers parent/itself/children).
**Key idea:** Greedy post-order with 3 states: not-covered, covered, has-camera.
**Complexity:** Time O(n), Space O(h).
```cpp
int minCameraCover(TreeNode* r) {
    int cameras = 0;
    // states: 0 = needs cover, 1 = covered, 2 = has camera
    function<int(TreeNode*)> dfs = [&](TreeNode* n) -> int {
        if (!n) return 1;
        int l = dfs(n->left), rr = dfs(n->right);
        if (l == 0 || rr == 0) { ++cameras; return 2; }
        if (l == 2 || rr == 2) return 1;
        return 0;
    };
    if (dfs(r) == 0) ++cameras;
    return cameras;
}
```

### 106. Recover BST (two swapped nodes) · Hard
**Statement:** Two nodes of a BST are swapped; recover it.
**Key idea:** Inorder scan finds the two out-of-order nodes; swap their values.
**Complexity:** Time O(n), Space O(h).
```cpp
void recoverTree(TreeNode* r) {
    TreeNode *first = nullptr, *second = nullptr, *prev = nullptr;
    function<void(TreeNode*)> in = [&](TreeNode* n) {
        if (!n) return;
        in(n->left);
        if (prev && prev->val > n->val) { if (!first) first = prev; second = n; }
        prev = n;
        in(n->right);
    };
    in(r);
    if (first && second) swap(first->val, second->val);
}
```

---

## Group 5 — Graphs (26 problems: 107–132)

### 107. Number of Islands · Medium
**Statement:** Count connected groups of '1's in a grid.
**Key idea:** DFS/BFS flood fill each unvisited land cell.
**Complexity:** Time O(mn), Space O(mn).
```cpp
int numIslands(vector<vector<char>>& g) {
    int R = g.size(), C = g[0].size(), cnt = 0;
    function<void(int,int)> dfs = [&](int i, int j) {
        if (i < 0 || j < 0 || i >= R || j >= C || g[i][j] != '1') return;
        g[i][j] = '0';
        dfs(i+1,j); dfs(i-1,j); dfs(i,j+1); dfs(i,j-1);
    };
    for (int i = 0; i < R; ++i) for (int j = 0; j < C; ++j)
        if (g[i][j] == '1') { ++cnt; dfs(i, j); }
    return cnt;
}
```

### 108. Clone Graph · Medium
**Statement:** Deep-copy a connected undirected graph.
**Key idea:** DFS/BFS with a map from original to clone.
**Complexity:** Time O(V+E), Space O(V).
```cpp
struct GNode { int val; vector<GNode*> neighbors; GNode(int v):val(v){} };
GNode* cloneGraph(GNode* node) {
    if (!node) return nullptr;
    unordered_map<GNode*, GNode*> mp;
    function<GNode*(GNode*)> dfs = [&](GNode* n) -> GNode* {
        if (mp.count(n)) return mp[n];
        GNode* copy = new GNode(n->val); mp[n] = copy;
        for (GNode* nb : n->neighbors) copy->neighbors.push_back(dfs(nb));
        return copy;
    };
    return dfs(node);
}
```

### 109. Course Schedule (cycle detection) · Medium
**Statement:** Can all courses be finished given prerequisites?
**Key idea:** Topological sort (Kahn's); a cycle means impossible.
**Complexity:** Time O(V+E), Space O(V+E).
```cpp
bool canFinish(int n, vector<vector<int>>& pre) {
    vector<vector<int>> adj(n); vector<int> indeg(n, 0);
    for (auto& p : pre) { adj[p[1]].push_back(p[0]); ++indeg[p[0]]; }
    queue<int> q; for (int i = 0; i < n; ++i) if (!indeg[i]) q.push(i);
    int seen = 0;
    while (!q.empty()) { int u = q.front(); q.pop(); ++seen;
        for (int v : adj[u]) if (--indeg[v] == 0) q.push(v); }
    return seen == n;
}
```

### 110. Course Schedule II (order) · Medium
**Statement:** Return a valid course order or empty if impossible.
**Key idea:** Kahn's topological sort collecting the order.
**Complexity:** Time O(V+E), Space O(V+E).
```cpp
vector<int> findOrder(int n, vector<vector<int>>& pre) {
    vector<vector<int>> adj(n); vector<int> indeg(n, 0), order;
    for (auto& p : pre) { adj[p[1]].push_back(p[0]); ++indeg[p[0]]; }
    queue<int> q; for (int i = 0; i < n; ++i) if (!indeg[i]) q.push(i);
    while (!q.empty()) { int u = q.front(); q.pop(); order.push_back(u);
        for (int v : adj[u]) if (--indeg[v] == 0) q.push(v); }
    return (int)order.size() == n ? order : vector<int>{};
}
```

### 111. Word Ladder · Hard
**Statement:** Shortest transformation length from begin to end word.
**Key idea:** BFS over words differing by one letter using wildcard patterns.
**Complexity:** Time O(N·L²), Space O(N·L).
```cpp
int ladderLength(string begin, string end, vector<string>& wl) {
    unordered_set<string> dict(wl.begin(), wl.end());
    if (!dict.count(end)) return 0;
    queue<string> q; q.push(begin); int steps = 1;
    while (!q.empty()) {
        int sz = q.size();
        while (sz--) {
            string w = q.front(); q.pop();
            if (w == end) return steps;
            for (int i = 0; i < (int)w.size(); ++i) { char old = w[i];
                for (char c = 'a'; c <= 'z'; ++c) { w[i] = c;
                    if (dict.count(w)) { dict.erase(w); q.push(w); } }
                w[i] = old; }
        }
        ++steps;
    }
    return 0;
}
```

### 112. Rotting Oranges · Medium
**Statement:** Minutes until all oranges rot (multi-source BFS).
**Key idea:** BFS from all rotten cells simultaneously, counting levels.
**Complexity:** Time O(mn), Space O(mn).
```cpp
int orangesRotting(vector<vector<int>>& g) {
    int R = g.size(), C = g[0].size(), fresh = 0, minutes = 0;
    queue<pair<int,int>> q;
    for (int i = 0; i < R; ++i) for (int j = 0; j < C; ++j) {
        if (g[i][j] == 2) q.push({i, j});
        else if (g[i][j] == 1) ++fresh;
    }
    int dx[] = {0,0,1,-1}, dy[] = {1,-1,0,0};
    while (!q.empty() && fresh) {
        int sz = q.size();
        while (sz--) { auto [x, y] = q.front(); q.pop();
            for (int d = 0; d < 4; ++d) { int nx = x+dx[d], ny = y+dy[d];
                if (nx>=0&&ny>=0&&nx<R&&ny<C&&g[nx][ny]==1) { g[nx][ny]=2; --fresh; q.push({nx,ny}); } } }
        ++minutes;
    }
    return fresh ? -1 : minutes;
}
```

### 113. Pacific Atlantic Water Flow · Medium
**Statement:** Cells from which water reaches both oceans.
**Key idea:** Reverse DFS from both ocean borders; intersect reachable sets.
**Complexity:** Time O(mn), Space O(mn).
```cpp
vector<vector<int>> pacificAtlantic(vector<vector<int>>& h) {
    int R = h.size(), C = h[0].size();
    vector<vector<bool>> pac(R, vector<bool>(C)), atl(R, vector<bool>(C));
    function<void(int,int,vector<vector<bool>>&)> dfs = [&](int i, int j, vector<vector<bool>>& vis) {
        vis[i][j] = true; int dx[]={0,0,1,-1}, dy[]={1,-1,0,0};
        for (int d = 0; d < 4; ++d) { int ni=i+dx[d], nj=j+dy[d];
            if (ni>=0&&nj>=0&&ni<R&&nj<C&&!vis[ni][nj]&&h[ni][nj]>=h[i][j]) dfs(ni,nj,vis); }
    };
    for (int i = 0; i < R; ++i) { dfs(i,0,pac); dfs(i,C-1,atl); }
    for (int j = 0; j < C; ++j) { dfs(0,j,pac); dfs(R-1,j,atl); }
    vector<vector<int>> res;
    for (int i = 0; i < R; ++i) for (int j = 0; j < C; ++j) if (pac[i][j]&&atl[i][j]) res.push_back({i,j});
    return res;
}
```

### 114. Dijkstra's Shortest Path · Medium
**Statement:** Shortest distances from a source (non-negative weights).
**Key idea:** Min-heap of (dist, node); relax neighbors.
**Complexity:** Time O((V+E) log V), Space O(V+E).
```cpp
vector<int> dijkstra(int n, vector<vector<pair<int,int>>>& adj, int src) {
    vector<int> dist(n, INT_MAX); dist[src] = 0;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    pq.push({0, src});
    while (!pq.empty()) { auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;
        for (auto [v, w] : adj[u]) if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w; pq.push({dist[v], v}); } }
    return dist;
}
```

### 115. Network Delay Time · Medium
**Statement:** Time for a signal to reach all nodes from source k.
**Key idea:** Dijkstra; answer is the max finite distance.
**Complexity:** Time O((V+E) log V), Space O(V+E).
```cpp
int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int,int>>> adj(n + 1);
    for (auto& t : times) adj[t[0]].push_back({t[1], t[2]});
    vector<int> dist(n + 1, INT_MAX); dist[k] = 0;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq; pq.push({0, k});
    while (!pq.empty()) { auto [d, u] = pq.top(); pq.pop(); if (d > dist[u]) continue;
        for (auto [v, w] : adj[u]) if (d + w < dist[v]) { dist[v] = d + w; pq.push({dist[v], v}); } }
    int ans = 0; for (int i = 1; i <= n; ++i) { if (dist[i] == INT_MAX) return -1; ans = max(ans, dist[i]); }
    return ans;
}
```

### 116. Cheapest Flights Within K Stops · Medium
**Statement:** Cheapest price from src to dst with at most k stops.
**Key idea:** Bellman-Ford limited to k+1 relaxations.
**Complexity:** Time O(k·E), Space O(V).
```cpp
int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {
    vector<int> dist(n, INT_MAX); dist[src] = 0;
    for (int i = 0; i <= k; ++i) {
        vector<int> tmp = dist;
        for (auto& f : flights) if (dist[f[0]] != INT_MAX)
            tmp[f[1]] = min(tmp[f[1]], dist[f[0]] + f[2]);
        dist = tmp;
    }
    return dist[dst] == INT_MAX ? -1 : dist[dst];
}
```

### 117. Union-Find (Disjoint Set) · Medium
**Statement:** Implement DSU with path compression and union by rank.
**Key idea:** Parent array; compress on find, attach shorter tree.
**Complexity:** Near O(α(n)) per op, Space O(n).
```cpp
struct DSU {
    vector<int> p, r;
    DSU(int n): p(n), r(n, 0) { iota(p.begin(), p.end(), 0); }
    int find(int x) { return p[x] == x ? x : p[x] = find(p[x]); }
    bool unite(int a, int b) { a = find(a); b = find(b); if (a == b) return false;
        if (r[a] < r[b]) swap(a, b); p[b] = a; if (r[a] == r[b]) ++r[a]; return true; }
};
```

### 118. Number of Connected Components · Medium
**Statement:** Count connected components in an undirected graph.
**Key idea:** Union all edges; count distinct roots.
**Complexity:** Time O(E·α(n)), Space O(n).
```cpp
int countComponents(int n, vector<vector<int>>& edges) {
    DSU d(n); int comp = n;
    for (auto& e : edges) if (d.unite(e[0], e[1])) --comp;
    return comp;
}
```

### 119. Redundant Connection · Medium
**Statement:** Find the edge that creates a cycle in a tree+1 edge.
**Key idea:** Union edges; the first uniting two already-connected nodes is the answer.
**Complexity:** Time O(E·α(n)), Space O(n).
```cpp
vector<int> findRedundantConnection(vector<vector<int>>& edges) {
    DSU d(edges.size() + 1);
    for (auto& e : edges) if (!d.unite(e[0], e[1])) return e;
    return {};
}
```

### 120. Graph Valid Tree · Medium
**Statement:** Does the graph form a valid tree?
**Key idea:** Exactly n-1 edges and fully connected (no cycle).
**Complexity:** Time O(E·α(n)), Space O(n).
```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    if ((int)edges.size() != n - 1) return false;
    DSU d(n); for (auto& e : edges) if (!d.unite(e[0], e[1])) return false;
    return true;
}
```

### 121. Course Schedule (DFS cycle) · Medium
**Statement:** Detect a cycle in a directed graph via coloring.
**Key idea:** DFS with white/gray/black states; a gray revisit is a cycle.
**Complexity:** Time O(V+E), Space O(V).
```cpp
bool hasCycleDirected(int n, vector<vector<int>>& adj) {
    vector<int> color(n, 0); // 0 white, 1 gray, 2 black
    function<bool(int)> dfs = [&](int u) -> bool {
        color[u] = 1;
        for (int v : adj[u]) { if (color[v] == 1) return true; if (color[v] == 0 && dfs(v)) return true; }
        color[u] = 2; return false;
    };
    for (int i = 0; i < n; ++i) if (color[i] == 0 && dfs(i)) return true;
    return false;
}
```

### 122. Bipartite Graph Check · Medium
**Statement:** Determine if a graph is 2-colorable.
**Key idea:** BFS/DFS coloring; adjacent nodes must differ.
**Complexity:** Time O(V+E), Space O(V).
```cpp
bool isBipartite(vector<vector<int>>& g) {
    int n = g.size(); vector<int> col(n, -1);
    for (int s = 0; s < n; ++s) if (col[s] == -1) {
        queue<int> q; q.push(s); col[s] = 0;
        while (!q.empty()) { int u = q.front(); q.pop();
            for (int v : g[u]) { if (col[v] == -1) { col[v] = col[u] ^ 1; q.push(v); }
                                 else if (col[v] == col[u]) return false; } }
    }
    return true;
}
```

### 123. Word Search (grid DFS) · Medium
**Statement:** Does a word exist in a grid via adjacent cells?
**Key idea:** DFS with backtracking, marking visited cells temporarily.
**Complexity:** Time O(mn·4^L), Space O(L).
```cpp
bool exist(vector<vector<char>>& b, string word) {
    int R = b.size(), C = b[0].size();
    function<bool(int,int,int)> dfs = [&](int i, int j, int k) -> bool {
        if (k == (int)word.size()) return true;
        if (i<0||j<0||i>=R||j>=C||b[i][j]!=word[k]) return false;
        char tmp = b[i][j]; b[i][j] = '#';
        bool found = dfs(i+1,j,k+1)||dfs(i-1,j,k+1)||dfs(i,j+1,k+1)||dfs(i,j-1,k+1);
        b[i][j] = tmp; return found;
    };
    for (int i = 0; i < R; ++i) for (int j = 0; j < C; ++j) if (dfs(i, j, 0)) return true;
    return false;
}
```

### 124. Surrounded Regions · Medium
**Statement:** Capture 'O' regions not connected to the border.
**Key idea:** Mark border-connected 'O's safe via DFS; flip the rest.
**Complexity:** Time O(mn), Space O(mn).
```cpp
void solve(vector<vector<char>>& b) {
    if (b.empty()) return;
    int R = b.size(), C = b[0].size();
    function<void(int,int)> dfs = [&](int i, int j) {
        if (i<0||j<0||i>=R||j>=C||b[i][j]!='O') return;
        b[i][j] = 'S'; dfs(i+1,j); dfs(i-1,j); dfs(i,j+1); dfs(i,j-1);
    };
    for (int i = 0; i < R; ++i) { dfs(i,0); dfs(i,C-1); }
    for (int j = 0; j < C; ++j) { dfs(0,j); dfs(R-1,j); }
    for (auto& row : b) for (char& c : row) c = (c == 'S') ? 'O' : 'X';
}
```

### 125. Shortest Path in Binary Matrix · Medium
**Statement:** Shortest 8-directional path from top-left to bottom-right through 0s.
**Key idea:** BFS counting steps.
**Complexity:** Time O(n²), Space O(n²).
```cpp
int shortestPathBinaryMatrix(vector<vector<int>>& g) {
    int n = g.size(); if (g[0][0] || g[n-1][n-1]) return -1;
    queue<pair<int,int>> q; q.push({0,0}); g[0][0] = 1; int len = 1;
    while (!q.empty()) { int sz = q.size();
        while (sz--) { auto [x,y] = q.front(); q.pop();
            if (x==n-1&&y==n-1) return len;
            for (int dx=-1; dx<=1; ++dx) for (int dy=-1; dy<=1; ++dy) {
                int nx=x+dx, ny=y+dy;
                if (nx>=0&&ny>=0&&nx<n&&ny<n&&g[nx][ny]==0) { g[nx][ny]=1; q.push({nx,ny}); } } }
        ++len; }
    return -1;
}
```

### 126. Kruskal's Minimum Spanning Tree · Medium
**Statement:** Total weight of the MST of a weighted undirected graph.
**Key idea:** Sort edges, add with Union-Find if they connect components.
**Complexity:** Time O(E log E), Space O(V).
```cpp
int kruskalMST(int n, vector<array<int,3>>& edges) { // {w, u, v}
    sort(edges.begin(), edges.end());
    DSU d(n); int total = 0, used = 0;
    for (auto& [w, u, v] : edges) if (d.unite(u, v)) { total += w; if (++used == n - 1) break; }
    return total;
}
```

### 127. Alien Dictionary · Hard
**Statement:** Derive character order from a sorted list of alien words.
**Key idea:** Build a precedence graph from adjacent word pairs; topological sort.
**Complexity:** Time O(total chars), Space O(1).
```cpp
string alienOrder(vector<string>& words) {
    unordered_map<char, unordered_set<char>> adj;
    unordered_map<char,int> indeg;
    for (auto& w : words) for (char c : w) indeg[c] = 0;
    for (int i = 0; i + 1 < (int)words.size(); ++i) {
        string& a = words[i]; string& b = words[i+1];
        int len = min(a.size(), b.size()), j = 0;
        for (; j < len; ++j) if (a[j] != b[j]) { if (!adj[a[j]].count(b[j])) { adj[a[j]].insert(b[j]); ++indeg[b[j]]; } break; }
        if (j == len && a.size() > b.size()) return ""; // invalid prefix
    }
    queue<char> q; for (auto& [c, d] : indeg) if (d == 0) q.push(c);
    string res;
    while (!q.empty()) { char c = q.front(); q.pop(); res += c;
        for (char nx : adj[c]) if (--indeg[nx] == 0) q.push(nx); }
    return res.size() == indeg.size() ? res : "";
}
```

### 128. Number of Provinces · Medium
**Statement:** Count friend circles in an adjacency matrix.
**Key idea:** Union-Find over the matrix; count roots.
**Complexity:** Time O(n²·α(n)), Space O(n).
```cpp
int findCircleNum(vector<vector<int>>& M) {
    int n = M.size(); DSU d(n); int comp = n;
    for (int i = 0; i < n; ++i) for (int j = i + 1; j < n; ++j)
        if (M[i][j] && d.unite(i, j)) --comp;
    return comp;
}
```

### 129. Minimum Height Trees · Medium
**Statement:** Find roots giving minimum-height trees.
**Key idea:** Trim leaves layer by layer until ≤2 centroids remain.
**Complexity:** Time O(V), Space O(V).
```cpp
vector<int> findMinHeightTrees(int n, vector<vector<int>>& edges) {
    if (n == 1) return {0};
    vector<vector<int>> adj(n); vector<int> deg(n, 0);
    for (auto& e : edges) { adj[e[0]].push_back(e[1]); adj[e[1]].push_back(e[0]); ++deg[e[0]]; ++deg[e[1]]; }
    queue<int> q; for (int i = 0; i < n; ++i) if (deg[i] == 1) q.push(i);
    int remaining = n;
    while (remaining > 2) { int sz = q.size(); remaining -= sz;
        while (sz--) { int u = q.front(); q.pop();
            for (int v : adj[u]) if (--deg[v] == 1) q.push(v); } }
    vector<int> res; while (!q.empty()) { res.push_back(q.front()); q.pop(); }
    return res;
}
```

### 130. Accounts Merge · Medium
**Statement:** Merge accounts sharing any email.
**Key idea:** Union-Find over emails; group emails by root, attach names.
**Complexity:** Time O(NK·α), Space O(NK).
```cpp
vector<vector<string>> accountsMerge(vector<vector<string>>& accts) {
    unordered_map<string,int> owner; unordered_map<string,string> name;
    DSU d(10000); int id = 0; unordered_map<string,int> emailId;
    auto getId = [&](const string& e){ if (!emailId.count(e)) emailId[e] = id++; return emailId[e]; };
    for (auto& a : accts) for (int i = 1; i < (int)a.size(); ++i) {
        name[a[i]] = a[0]; getId(a[i]);
        if (i > 1) d.unite(getId(a[1]), getId(a[i]));
    }
    unordered_map<int, set<string>> groups;
    for (auto& [e, i] : emailId) groups[d.find(i)].insert(e);
    vector<vector<string>> res;
    for (auto& [root, emails] : groups) {
        vector<string> acc{name[*emails.begin()]};
        acc.insert(acc.end(), emails.begin(), emails.end());
        res.push_back(move(acc));
    }
    return res;
}
```

### 131. Floyd-Warshall All-Pairs Shortest Paths · Hard
**Statement:** Shortest distances between all pairs of vertices.
**Key idea:** DP over intermediate vertices `dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])`.
**Complexity:** Time O(V³), Space O(V²).
```cpp
void floydWarshall(vector<vector<int>>& dist) { // INF for no edge, 0 on diagonal
    int n = dist.size();
    for (int k = 0; k < n; ++k)
        for (int i = 0; i < n; ++i)
            for (int j = 0; j < n; ++j)
                if (dist[i][k] < INT_MAX && dist[k][j] < INT_MAX)
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
}
```

### 132. Reconstruct Itinerary (Hierholzer) · Hard
**Statement:** Reconstruct an Eulerian path from JFK using all tickets.
**Key idea:** Hierholzer's algorithm with lexical order; post-order append.
**Complexity:** Time O(E log E), Space O(E).
```cpp
vector<string> findItinerary(vector<vector<string>>& tickets) {
    unordered_map<string, multiset<string>> adj;
    for (auto& t : tickets) adj[t[0]].insert(t[1]);
    vector<string> route;
    function<void(const string&)> dfs = [&](const string& u) {
        auto& dst = adj[u];
        while (!dst.empty()) { string v = *dst.begin(); dst.erase(dst.begin()); dfs(v); }
        route.push_back(u);
    };
    dfs("JFK");
    reverse(route.begin(), route.end());
    return route;
}
```

---

## Group 6 — Heaps / Priority Queues (15 problems: 133–147)

### 133. Kth Largest Element in an Array · Medium
**Statement:** Find the k-th largest element.
**Key idea:** Min-heap of size k (or `nth_element` for O(n) average).
**Complexity:** Time O(n log k), Space O(k).
```cpp
int findKthLargest(vector<int>& a, int k) {
    priority_queue<int, vector<int>, greater<>> pq;
    for (int x : a) { pq.push(x); if ((int)pq.size() > k) pq.pop(); }
    return pq.top();
}
```

### 134. Top K Frequent Elements · Medium
**Statement:** Return the k most frequent elements.
**Key idea:** Count with a hash map, then bucket sort or a size-k heap.
**Complexity:** Time O(n log k), Space O(n).
```cpp
vector<int> topKFrequent(vector<int>& a, int k) {
    unordered_map<int,int> cnt; for (int x : a) cnt[x]++;
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;
    for (auto& [v, c] : cnt) { pq.push({c, v}); if ((int)pq.size() > k) pq.pop(); }
    vector<int> res; while (!pq.empty()) { res.push_back(pq.top().second); pq.pop(); }
    return res;
}
```

### 135. Merge k Sorted Lists (heap) · Hard
**Statement:** Merge k sorted linked lists.
**Key idea:** Min-heap of current heads. (See #57 for implementation.)
**Complexity:** Time O(N log k), Space O(k).
```cpp
// Identical to problem 57: use a min-heap keyed by node value.
```

### 136. Find Median from Data Stream · Hard
**Statement:** Support add(num) and findMedian on a stream.
**Key idea:** Max-heap (lower half) + min-heap (upper half), balanced sizes.
**Complexity:** add O(log n), median O(1), Space O(n).
```cpp
class MedianFinder {
    priority_queue<int> lo;                              // max-heap
    priority_queue<int, vector<int>, greater<>> hi;      // min-heap
public:
    void addNum(int x) {
        lo.push(x); hi.push(lo.top()); lo.pop();
        if (hi.size() > lo.size()) { lo.push(hi.top()); hi.pop(); }
    }
    double findMedian() {
        return lo.size() > hi.size() ? lo.top() : (lo.top() + hi.top()) / 2.0;
    }
};
```

### 137. K Closest Points to Origin · Medium
**Statement:** Return the k points closest to the origin.
**Key idea:** Max-heap of size k by squared distance (or `nth_element`).
**Complexity:** Time O(n log k), Space O(k).
```cpp
vector<vector<int>> kClosest(vector<vector<int>>& pts, int k) {
    priority_queue<pair<int,int>> pq; // {dist, index}
    for (int i = 0; i < (int)pts.size(); ++i) {
        int d = pts[i][0]*pts[i][0] + pts[i][1]*pts[i][1];
        pq.push({d, i}); if ((int)pq.size() > k) pq.pop();
    }
    vector<vector<int>> res; while (!pq.empty()) { res.push_back(pts[pq.top().second]); pq.pop(); }
    return res;
}
```

### 138. Task Scheduler · Medium
**Statement:** Minimum time to run tasks with cooldown n between same tasks.
**Key idea:** Fill idle slots around the most frequent task (greedy formula).
**Complexity:** Time O(n), Space O(1).
```cpp
int leastInterval(vector<char>& tasks, int n) {
    array<int,26> cnt{}; for (char c : tasks) cnt[c - 'A']++;
    int mx = *max_element(cnt.begin(), cnt.end());
    int maxCount = count(cnt.begin(), cnt.end(), mx);
    return max((int)tasks.size(), (mx - 1) * (n + 1) + maxCount);
}
```

### 139. Reorganize String · Medium
**Statement:** Rearrange so no two adjacent characters are equal.
**Key idea:** Greedily place the most frequent char, deferring the previous one.
**Complexity:** Time O(n log 26), Space O(1).
```cpp
string reorganizeString(string s) {
    array<int,26> cnt{}; for (char c : s) cnt[c-'a']++;
    priority_queue<pair<int,char>> pq;
    for (int i = 0; i < 26; ++i) if (cnt[i]) pq.push({cnt[i], char('a'+i)});
    string res; pair<int,char> prev = {0, '#'};
    while (!pq.empty()) {
        auto [c, ch] = pq.top(); pq.pop();
        res += ch;
        if (prev.first > 0) pq.push(prev);
        prev = {c - 1, ch};
    }
    return (int)res.size() == (int)s.size() ? res : "";
}
```

### 140. Kth Largest Element in a Stream · Easy
**Statement:** Maintain the k-th largest as numbers arrive.
**Key idea:** Min-heap of size k; the top is the answer.
**Complexity:** add O(log k), Space O(k).
```cpp
class KthLargest {
    priority_queue<int, vector<int>, greater<>> pq; int k;
public:
    KthLargest(int k_, vector<int>& nums): k(k_) { for (int x : nums) add(x); }
    int add(int val) { pq.push(val); if ((int)pq.size() > k) pq.pop(); return pq.top(); }
};
```

### 141. Sort Characters by Frequency · Medium
**Statement:** Sort characters in decreasing frequency.
**Key idea:** Count, then heap or sort by frequency.
**Complexity:** Time O(n log n), Space O(n).
```cpp
string frequencySort(string s) {
    unordered_map<char,int> cnt; for (char c : s) cnt[c]++;
    vector<pair<int,char>> v; for (auto& [c, f] : cnt) v.push_back({f, c});
    sort(v.rbegin(), v.rend());
    string res; for (auto& [f, c] : v) res += string(f, c);
    return res;
}
```

### 142. Smallest Range Covering K Lists · Hard
**Statement:** Smallest range including at least one number from each of k lists.
**Key idea:** Min-heap over one element per list; track the current max.
**Complexity:** Time O(N log k), Space O(k).
```cpp
vector<int> smallestRange(vector<vector<int>>& nums) {
    priority_queue<array<int,3>, vector<array<int,3>>, greater<>> pq; // {val, list, idx}
    int curMax = INT_MIN;
    for (int i = 0; i < (int)nums.size(); ++i) { pq.push({nums[i][0], i, 0}); curMax = max(curMax, nums[i][0]); }
    vector<int> best = {-100000, 100000};
    while (true) {
        auto [val, li, idx] = pq.top(); pq.pop();
        if (curMax - val < best[1] - best[0]) best = {val, curMax};
        if (idx + 1 == (int)nums[li].size()) break;
        int nxt = nums[li][idx+1]; curMax = max(curMax, nxt); pq.push({nxt, li, idx+1});
    }
    return best;
}
```

### 143. Ugly Number II · Medium
**Statement:** Find the n-th number whose only prime factors are 2, 3, 5.
**Key idea:** Min-heap or 3-pointer DP merging multiples.
**Complexity:** Time O(n), Space O(n).
```cpp
int nthUglyNumber(int n) {
    vector<int> dp(n); dp[0] = 1; int i2=0, i3=0, i5=0;
    for (int i = 1; i < n; ++i) {
        int n2 = dp[i2]*2, n3 = dp[i3]*3, n5 = dp[i5]*5;
        dp[i] = min({n2, n3, n5});
        if (dp[i] == n2) ++i2; if (dp[i] == n3) ++i3; if (dp[i] == n5) ++i5;
    }
    return dp[n-1];
}
```

### 144. Furthest Building You Can Reach · Medium
**Statement:** Reach the furthest building using bricks and ladders on climbs.
**Key idea:** Use ladders for the largest climbs (min-heap of used climbs), bricks otherwise.
**Complexity:** Time O(n log L), Space O(L).
```cpp
int furthestBuilding(vector<int>& h, int bricks, int ladders) {
    priority_queue<int, vector<int>, greater<>> pq;
    for (int i = 0; i + 1 < (int)h.size(); ++i) {
        int diff = h[i+1] - h[i];
        if (diff > 0) {
            pq.push(diff);
            if ((int)pq.size() > ladders) { bricks -= pq.top(); pq.pop(); if (bricks < 0) return i; }
        }
    }
    return h.size() - 1;
}
```

### 145. Minimum Cost to Connect Sticks · Medium
**Statement:** Minimum cost to combine sticks (cost = sum of two).
**Key idea:** Always merge the two smallest (Huffman-style) via a min-heap.
**Complexity:** Time O(n log n), Space O(n).
```cpp
int connectSticks(vector<int>& sticks) {
    priority_queue<int, vector<int>, greater<>> pq(sticks.begin(), sticks.end());
    int cost = 0;
    while (pq.size() > 1) { int a = pq.top(); pq.pop(); int b = pq.top(); pq.pop();
        cost += a + b; pq.push(a + b); }
    return cost;
}
```

### 146. Single-Threaded CPU · Medium
**Statement:** Order of task execution for a single CPU by availability then duration.
**Key idea:** Sort by enqueue time; min-heap of available tasks by (duration, index).
**Complexity:** Time O(n log n), Space O(n).
```cpp
vector<int> getOrder(vector<vector<int>>& tasks) {
    int n = tasks.size();
    vector<array<long,3>> t(n); // {enqueue, duration, index}
    for (int i = 0; i < n; ++i) t[i] = {tasks[i][0], tasks[i][1], (long)i};
    sort(t.begin(), t.end());
    priority_queue<pair<long,long>, vector<pair<long,long>>, greater<>> pq; // {duration, index}
    vector<int> res; long time = 0; int i = 0;
    while ((int)res.size() < n) {
        while (i < n && t[i][0] <= time) { pq.push({t[i][1], t[i][2]}); ++i; }
        if (pq.empty()) { time = t[i][0]; continue; }
        auto [dur, idx] = pq.top(); pq.pop();
        time += dur; res.push_back(idx);
    }
    return res;
}
```

### 147. IPO (Maximize Capital) · Hard
**Statement:** Pick up to k projects to maximize capital under a starting budget.
**Key idea:** Sort by capital; max-heap of affordable profits; greedily pick the best.
**Complexity:** Time O(n log n), Space O(n).
```cpp
int findMaximizedCapital(int k, int w, vector<int>& profits, vector<int>& capital) {
    int n = profits.size();
    vector<pair<int,int>> proj(n);
    for (int i = 0; i < n; ++i) proj[i] = {capital[i], profits[i]};
    sort(proj.begin(), proj.end());
    priority_queue<int> pq; int i = 0;
    while (k--) {
        while (i < n && proj[i].first <= w) pq.push(proj[i++].second);
        if (pq.empty()) break;
        w += pq.top(); pq.pop();
    }
    return w;
}
```

---

## Group 7 — Hashing (18 problems: 148–165)

### 148. Two Sum (hash) · Easy
**Statement:** Indices of two numbers adding to target. (See #1.)
**Key idea:** Value→index map.
**Complexity:** Time O(n), Space O(n).
```cpp
// See problem 1.
```

### 149. Group Anagrams (hash) · Medium
**Statement:** Group anagrams together. (See #12.)
**Key idea:** Sorted string as key.
**Complexity:** Time O(nk log k), Space O(nk).
```cpp
// See problem 12.
```

### 150. Valid Sudoku · Medium
**Statement:** Validate a partially filled Sudoku board.
**Key idea:** Hash sets per row, column, and 3×3 box.
**Complexity:** Time O(1) (81 cells), Space O(1).
```cpp
bool isValidSudoku(vector<vector<char>>& b) {
    array<set<char>,9> row, col, box;
    for (int i = 0; i < 9; ++i) for (int j = 0; j < 9; ++j) {
        char c = b[i][j]; if (c == '.') continue;
        int bIdx = (i/3)*3 + j/3;
        if (!row[i].insert(c).second || !col[j].insert(c).second || !box[bIdx].insert(c).second) return false;
    }
    return true;
}
```

### 151. Longest Consecutive Sequence · Medium
**Statement:** Longest run of consecutive integers. (See #31.)
**Key idea:** Hash set, count from sequence starts.
**Complexity:** Time O(n), Space O(n).
```cpp
// See problem 31.
```

### 152. Subarray Sum Equals K · Medium
**Statement:** Count subarrays summing to k. (See #32.)
**Key idea:** Prefix-sum count map.
**Complexity:** Time O(n), Space O(n).
```cpp
// See problem 32.
```

### 153. Four Sum Count · Medium
**Statement:** Count tuples (i,j,k,l) with A[i]+B[j]+C[k]+D[l]=0 across four arrays.
**Key idea:** Hash all A+B sums; look up -(C+D).
**Complexity:** Time O(n²), Space O(n²).
```cpp
int fourSumCount(vector<int>& A, vector<int>& B, vector<int>& C, vector<int>& D) {
    unordered_map<int,int> ab;
    for (int a : A) for (int b : B) ab[a + b]++;
    int res = 0;
    for (int c : C) for (int d : D) res += ab[-(c + d)];
    return res;
}
```

### 154. Isomorphic Strings · Easy
**Statement:** Check if characters in s can be consistently mapped to t.
**Key idea:** Two maps enforcing a bijection.
**Complexity:** Time O(n), Space O(1).
```cpp
bool isIsomorphic(string s, string t) {
    array<int,256> ms{}, mt{}; ms.fill(-1); mt.fill(-1);
    for (int i = 0; i < (int)s.size(); ++i) {
        if (ms[s[i]] != mt[t[i]]) return false;
        ms[s[i]] = mt[t[i]] = i;
    }
    return true;
}
```

### 155. Word Pattern · Easy
**Statement:** Check if a string of words follows a letter pattern.
**Key idea:** Bijection between pattern chars and words via two maps.
**Complexity:** Time O(n), Space O(n).
```cpp
bool wordPattern(string pattern, string s) {
    unordered_map<char,string> c2w; unordered_map<string,char> w2c;
    stringstream ss(s); string w; int i = 0;
    for (; ss >> w; ++i) {
        if (i >= (int)pattern.size()) return false;
        char c = pattern[i];
        if (c2w.count(c) && c2w[c] != w) return false;
        if (w2c.count(w) && w2c[w] != c) return false;
        c2w[c] = w; w2c[w] = c;
    }
    return i == (int)pattern.size();
}
```

### 156. First Unique Character · Easy
**Statement:** Index of the first non-repeating character.
**Key idea:** Frequency array, then scan for count 1.
**Complexity:** Time O(n), Space O(1).
```cpp
int firstUniqChar(string s) {
    array<int,26> cnt{}; for (char c : s) cnt[c-'a']++;
    for (int i = 0; i < (int)s.size(); ++i) if (cnt[s[i]-'a'] == 1) return i;
    return -1;
}
```

### 157. Ransom Note · Easy
**Statement:** Can ransomNote be built from magazine letters?
**Key idea:** Count magazine letters, decrement for note.
**Complexity:** Time O(n), Space O(1).
```cpp
bool canConstruct(string note, string mag) {
    array<int,26> cnt{}; for (char c : mag) cnt[c-'a']++;
    for (char c : note) if (--cnt[c-'a'] < 0) return false;
    return true;
}
```

### 158. Longest Substring with At Most K Distinct · Medium
**Statement:** Longest substring with at most k distinct characters.
**Key idea:** Sliding window with a hash map of counts.
**Complexity:** Time O(n), Space O(k).
```cpp
int lengthOfLongestSubstringKDistinct(string s, int k) {
    unordered_map<char,int> cnt; int l = 0, best = 0;
    for (int r = 0; r < (int)s.size(); ++r) {
        cnt[s[r]]++;
        while ((int)cnt.size() > k) { if (--cnt[s[l]] == 0) cnt.erase(s[l]); ++l; }
        best = max(best, r - l + 1);
    }
    return best;
}
```

### 159. Continuous Subarray Sum (multiple of k) · Medium
**Statement:** Is there a subarray of length ≥2 summing to a multiple of k?
**Key idea:** Store first index of each prefix-sum remainder mod k.
**Complexity:** Time O(n), Space O(k).
```cpp
bool checkSubarraySum(vector<int>& a, int k) {
    unordered_map<int,int> seen{{0,-1}}; int sum = 0;
    for (int i = 0; i < (int)a.size(); ++i) {
        sum += a[i]; int r = k ? sum % k : sum;
        if (seen.count(r)) { if (i - seen[r] >= 2) return true; }
        else seen[r] = i;
    }
    return false;
}
```

### 160. Longest Palindrome by Rearranging · Easy
**Statement:** Longest palindrome length buildable from given letters.
**Key idea:** Sum even counts; add one odd char as the center.
**Complexity:** Time O(n), Space O(1).
```cpp
int longestPalindromeBuild(string s) {
    array<int,128> cnt{}; for (char c : s) cnt[c]++;
    int len = 0; bool odd = false;
    for (int c : cnt) { len += c / 2 * 2; if (c % 2) odd = true; }
    return len + (odd ? 1 : 0);
}
```

### 161. Find All Duplicates in an Array · Medium
**Statement:** Find all values appearing twice (values in 1..n).
**Key idea:** Use sign of `a[abs(x)-1]` as a presence marker.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> findDuplicates(vector<int>& a) {
    vector<int> res;
    for (int x : a) { int i = abs(x) - 1; if (a[i] < 0) res.push_back(i + 1); else a[i] = -a[i]; }
    return res;
}
```

### 162. Subarrays with K Different Integers · Hard
**Statement:** Count subarrays with exactly k distinct integers.
**Key idea:** atMost(k) - atMost(k-1) with a sliding window.
**Complexity:** Time O(n), Space O(k).
```cpp
int subarraysWithKDistinct(vector<int>& a, int k) {
    auto atMost = [&](int m) {
        unordered_map<int,int> cnt; int l = 0, res = 0;
        for (int r = 0; r < (int)a.size(); ++r) {
            if (cnt[a[r]]++ == 0) --m;
            while (m < 0) if (--cnt[a[l++]] == 0) ++m;
            res += r - l + 1;
        }
        return res;
    };
    return atMost(k) - atMost(k - 1);
}
```

### 163. Design HashMap · Easy
**Statement:** Implement a hash map without built-in maps.
**Key idea:** Bucket array with separate chaining.
**Complexity:** Average O(1) per op, Space O(n).
```cpp
class MyHashMap {
    static const int N = 769;
    vector<list<pair<int,int>>> buckets{N};
    list<pair<int,int>>& b(int k) { return buckets[k % N]; }
public:
    void put(int key, int val) {
        for (auto& p : b(key)) if (p.first == key) { p.second = val; return; }
        b(key).push_back({key, val});
    }
    int get(int key) { for (auto& p : b(key)) if (p.first == key) return p.second; return -1; }
    void remove(int key) { b(key).remove_if([&](auto& p){ return p.first == key; }); }
};
```

### 164. Insert Delete GetRandom O(1) · Medium
**Statement:** Support insert, remove, getRandom all in O(1).
**Key idea:** Vector for random access + map value→index; swap-remove.
**Complexity:** Time O(1) avg, Space O(n).
```cpp
class RandomizedSet {
    vector<int> vals; unordered_map<int,int> idx;
public:
    bool insert(int x) { if (idx.count(x)) return false; idx[x] = vals.size(); vals.push_back(x); return true; }
    bool remove(int x) { if (!idx.count(x)) return false;
        int i = idx[x], last = vals.back();
        vals[i] = last; idx[last] = i; vals.pop_back(); idx.erase(x); return true; }
    int getRandom() { return vals[rand() % vals.size()]; }
};
```

### 165. Longest Substring with Same Letters after K Replacements · Medium
**Statement:** Longest substring achievable with ≤k character replacements.
**Key idea:** Sliding window tracking the most frequent char count.
**Complexity:** Time O(n), Space O(1).
```cpp
int characterReplacement(string s, int k) {
    array<int,26> cnt{}; int l = 0, maxFreq = 0, best = 0;
    for (int r = 0; r < (int)s.size(); ++r) {
        maxFreq = max(maxFreq, ++cnt[s[r]-'a']);
        while (r - l + 1 - maxFreq > k) --cnt[s[l++]-'a'];
        best = max(best, r - l + 1);
    }
    return best;
}
```

---

## Group 8 — Two Pointers (16 problems: 166–181)

### 166. Two Sum II (sorted) · Medium
**Statement:** Find two numbers in a sorted array summing to target.
**Key idea:** Pointers from both ends, move based on the sum.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> twoSumSorted(vector<int>& a, int target) {
    int l = 0, r = a.size() - 1;
    while (l < r) { int s = a[l] + a[r];
        if (s == target) return {l + 1, r + 1};
        if (s < target) ++l; else --r; }
    return {};
}
```

### 167. 3Sum · Medium
**Statement:** Find all unique triplets summing to zero.
**Key idea:** Sort; fix one element, two-pointer the rest, skip duplicates.
**Complexity:** Time O(n²), Space O(1).
```cpp
vector<vector<int>> threeSum(vector<int>& a) {
    sort(a.begin(), a.end()); vector<vector<int>> res; int n = a.size();
    for (int i = 0; i < n - 2; ++i) {
        if (i && a[i] == a[i-1]) continue;
        int l = i + 1, r = n - 1;
        while (l < r) { int s = a[i] + a[l] + a[r];
            if (s < 0) ++l; else if (s > 0) --r;
            else { res.push_back({a[i], a[l], a[r]});
                while (l < r && a[l] == a[l+1]) ++l; while (l < r && a[r] == a[r-1]) --r; ++l; --r; } }
    }
    return res;
}
```

### 168. 3Sum Closest · Medium
**Statement:** Find the triplet sum closest to target.
**Key idea:** Sort + two pointers, tracking the closest sum.
**Complexity:** Time O(n²), Space O(1).
```cpp
int threeSumClosest(vector<int>& a, int target) {
    sort(a.begin(), a.end()); int n = a.size(), best = a[0]+a[1]+a[2];
    for (int i = 0; i < n - 2; ++i) {
        int l = i + 1, r = n - 1;
        while (l < r) { int s = a[i] + a[l] + a[r];
            if (abs(s - target) < abs(best - target)) best = s;
            if (s < target) ++l; else if (s > target) --r; else return s; }
    }
    return best;
}
```

### 169. 4Sum · Medium
**Statement:** Find all unique quadruplets summing to target.
**Key idea:** Sort; two nested loops + two pointers, skip duplicates.
**Complexity:** Time O(n³), Space O(1).
```cpp
vector<vector<int>> fourSum(vector<int>& a, int target) {
    sort(a.begin(), a.end()); int n = a.size(); vector<vector<int>> res;
    for (int i = 0; i < n - 3; ++i) { if (i && a[i]==a[i-1]) continue;
        for (int j = i + 1; j < n - 2; ++j) { if (j > i+1 && a[j]==a[j-1]) continue;
            int l = j + 1, r = n - 1;
            while (l < r) { long s = (long)a[i]+a[j]+a[l]+a[r];
                if (s < target) ++l; else if (s > target) --r;
                else { res.push_back({a[i],a[j],a[l],a[r]});
                    while (l<r&&a[l]==a[l+1]) ++l; while (l<r&&a[r]==a[r-1]) --r; ++l; --r; } } } }
    return res;
}
```

### 170. Remove Duplicates from Sorted Array · Easy
**Statement:** Remove duplicates in place, return new length.
**Key idea:** Slow/fast pointers; write unique values.
**Complexity:** Time O(n), Space O(1).
```cpp
int removeDuplicates(vector<int>& a) {
    if (a.empty()) return 0;
    int w = 1;
    for (int i = 1; i < (int)a.size(); ++i) if (a[i] != a[w-1]) a[w++] = a[i];
    return w;
}
```

### 171. Remove Element · Easy
**Statement:** Remove all instances of a value in place.
**Key idea:** Write pointer skips the target value.
**Complexity:** Time O(n), Space O(1).
```cpp
int removeElement(vector<int>& a, int val) {
    int w = 0;
    for (int x : a) if (x != val) a[w++] = x;
    return w;
}
```

### 172. Squares of a Sorted Array · Easy
**Statement:** Return sorted squares of a sorted array.
**Key idea:** Two pointers from the ends fill the result from the back.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> sortedSquares(vector<int>& a) {
    int n = a.size(); vector<int> res(n); int l = 0, r = n - 1;
    for (int i = n - 1; i >= 0; --i)
        if (abs(a[l]) > abs(a[r])) res[i] = a[l]*a[l], ++l; else res[i] = a[r]*a[r], --r;
    return res;
}
```

### 173. Valid Palindrome II (one deletion) · Easy
**Statement:** Can the string become a palindrome after deleting at most one char?
**Key idea:** Two pointers; on mismatch try skipping either side.
**Complexity:** Time O(n), Space O(1).
```cpp
bool validPalindromeII(string s) {
    auto ok = [&](int l, int r) { while (l < r) { if (s[l++] != s[r--]) return false; } return true; };
    int l = 0, r = s.size() - 1;
    while (l < r) { if (s[l] != s[r]) return ok(l+1, r) || ok(l, r-1); ++l; --r; }
    return true;
}
```

### 174. Merge Sorted Array (two pointers) · Easy
**Statement:** Merge two sorted arrays in place. (See #8.)
**Key idea:** Fill from the back.
**Complexity:** Time O(m+n), Space O(1).
```cpp
// See problem 8.
```

### 175. Partition Labels · Medium
**Statement:** Partition a string so each letter appears in one part; return sizes.
**Key idea:** Record last index of each char; extend the partition to that boundary.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> partitionLabels(string s) {
    array<int,26> last{}; for (int i = 0; i < (int)s.size(); ++i) last[s[i]-'a'] = i;
    vector<int> res; int start = 0, end = 0;
    for (int i = 0; i < (int)s.size(); ++i) { end = max(end, last[s[i]-'a']);
        if (i == end) { res.push_back(end - start + 1); start = i + 1; } }
    return res;
}
```

### 176. Backspace String Compare · Easy
**Statement:** Compare two strings interpreting '#' as backspace.
**Key idea:** Two pointers scanning from the end, skipping deleted chars.
**Complexity:** Time O(n), Space O(1).
```cpp
bool backspaceCompare(string s, string t) {
    auto next = [](const string& x, int i) { int skip = 0;
        while (i >= 0) { if (x[i] == '#') ++skip; else if (skip) --skip; else break; --i; } return i; };
    int i = s.size()-1, j = t.size()-1;
    while (i >= 0 || j >= 0) {
        i = next(s, i); j = next(t, j);
        if (i >= 0 && j >= 0) { if (s[i] != t[j]) return false; }
        else if (i >= 0 || j >= 0) return false;
        --i; --j;
    }
    return true;
}
```

### 177. Boats to Save People · Medium
**Statement:** Minimum boats (limit weight, ≤2 people each).
**Key idea:** Sort; pair the lightest with the heaviest if they fit.
**Complexity:** Time O(n log n), Space O(1).
```cpp
int numRescueBoats(vector<int>& p, int limit) {
    sort(p.begin(), p.end()); int l = 0, r = p.size() - 1, boats = 0;
    while (l <= r) { if (p[l] + p[r] <= limit) ++l; --r; ++boats; }
    return boats;
}
```

### 178. Sort Array by Parity · Easy
**Statement:** Move all even numbers before odd numbers.
**Key idea:** Two pointers swapping out-of-place values.
**Complexity:** Time O(n), Space O(1).
```cpp
vector<int> sortArrayByParity(vector<int>& a) {
    int l = 0, r = a.size() - 1;
    while (l < r) { if (a[l] % 2 == 0) ++l; else if (a[r] % 2 == 1) --r; else swap(a[l++], a[r--]); }
    return a;
}
```

### 179. Interval List Intersections · Medium
**Statement:** Find intersections of two sorted interval lists.
**Key idea:** Two pointers; overlap = [max start, min end]; advance the earlier end.
**Complexity:** Time O(m+n), Space O(m+n).
```cpp
vector<vector<int>> intervalIntersection(vector<vector<int>>& A, vector<vector<int>>& B) {
    vector<vector<int>> res; int i = 0, j = 0;
    while (i < (int)A.size() && j < (int)B.size()) {
        int lo = max(A[i][0], B[j][0]), hi = min(A[i][1], B[j][1]);
        if (lo <= hi) res.push_back({lo, hi});
        if (A[i][1] < B[j][1]) ++i; else ++j;
    }
    return res;
}
```

### 180. Trapping Rain Water (two pointers) · Hard
**Statement:** Trapped water. (See #27.)
**Key idea:** Two pointers with running maxima.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 27.
```

### 181. Dutch National Flag / Sort Colors · Medium
**Statement:** Sort 0/1/2 array in one pass. (See #30.)
**Key idea:** Three-way partitioning.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 30.
```

---

## Group 9 — Sliding Window (14 problems: 182–195)

### 182. Longest Substring Without Repeating Characters · Medium
**Statement:** Longest distinct-character substring. (See #37.)
**Key idea:** Window with last-seen index.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 37.
```

### 183. Minimum Size Subarray Sum · Medium
**Statement:** Smallest subarray length with sum ≥ target.
**Key idea:** Expand right, shrink left while sum ≥ target.
**Complexity:** Time O(n), Space O(1).
```cpp
int minSubArrayLen(int target, vector<int>& a) {
    int l = 0, sum = 0, best = INT_MAX;
    for (int r = 0; r < (int)a.size(); ++r) {
        sum += a[r];
        while (sum >= target) { best = min(best, r - l + 1); sum -= a[l++]; }
    }
    return best == INT_MAX ? 0 : best;
}
```

### 184. Maximum Average Subarray I · Easy
**Statement:** Maximum average of any subarray of length k.
**Key idea:** Fixed-size window sum.
**Complexity:** Time O(n), Space O(1).
```cpp
double findMaxAverage(vector<int>& a, int k) {
    double sum = 0; for (int i = 0; i < k; ++i) sum += a[i];
    double best = sum;
    for (int i = k; i < (int)a.size(); ++i) { sum += a[i] - a[i-k]; best = max(best, sum); }
    return best / k;
}
```

### 185. Permutation in String · Medium
**Statement:** Does s2 contain a permutation of s1?
**Key idea:** Fixed window comparing frequency counts. (Like #18.)
**Complexity:** Time O(n), Space O(1).
```cpp
bool checkInclusion(string s1, string s2) {
    if (s1.size() > s2.size()) return false;
    array<int,26> need{}, win{};
    for (char c : s1) need[c-'a']++;
    for (int i = 0; i < (int)s2.size(); ++i) {
        win[s2[i]-'a']++;
        if (i >= (int)s1.size()) win[s2[i-s1.size()]-'a']--;
        if (win == need) return true;
    }
    return false;
}
```

### 186. Longest Repeating Character Replacement · Medium
**Statement:** Longest substring of one char after ≤k replacements. (See #165.)
**Key idea:** Window tracking max frequency.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 165.
```

### 187. Sliding Window Maximum · Hard
**Statement:** Max of each window of size k. (See #72.)
**Key idea:** Monotonic deque.
**Complexity:** Time O(n), Space O(k).
```cpp
// See problem 72.
```

### 188. Fruit Into Baskets · Medium
**Statement:** Longest subarray with at most 2 distinct values.
**Key idea:** Sliding window with ≤2 distinct (special case of #158).
**Complexity:** Time O(n), Space O(1).
```cpp
int totalFruit(vector<int>& a) {
    unordered_map<int,int> cnt; int l = 0, best = 0;
    for (int r = 0; r < (int)a.size(); ++r) {
        cnt[a[r]]++;
        while (cnt.size() > 2) { if (--cnt[a[l]] == 0) cnt.erase(a[l]); ++l; }
        best = max(best, r - l + 1);
    }
    return best;
}
```

### 189. Max Consecutive Ones III · Medium
**Statement:** Longest run of 1s if you can flip at most k zeros.
**Key idea:** Window allowing at most k zeros.
**Complexity:** Time O(n), Space O(1).
```cpp
int longestOnes(vector<int>& a, int k) {
    int l = 0, zeros = 0, best = 0;
    for (int r = 0; r < (int)a.size(); ++r) {
        if (a[r] == 0) ++zeros;
        while (zeros > k) if (a[l++] == 0) --zeros;
        best = max(best, r - l + 1);
    }
    return best;
}
```

### 190. Minimum Window Substring · Hard
**Statement:** Smallest window containing all of t. (See #38.)
**Key idea:** Expanding/contracting window with need counts.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 38.
```

### 191. Subarray Product Less Than K · Medium
**Statement:** Count subarrays with product < k.
**Key idea:** Window; shrink while product ≥ k; add window length.
**Complexity:** Time O(n), Space O(1).
```cpp
int numSubarrayProductLessThanK(vector<int>& a, int k) {
    if (k <= 1) return 0;
    int l = 0, prod = 1, res = 0;
    for (int r = 0; r < (int)a.size(); ++r) {
        prod *= a[r];
        while (prod >= k) prod /= a[l++];
        res += r - l + 1;
    }
    return res;
}
```

### 192. Count Number of Nice Subarrays · Medium
**Statement:** Count subarrays with exactly k odd numbers.
**Key idea:** atMost(k) - atMost(k-1), counting odds in the window.
**Complexity:** Time O(n), Space O(1).
```cpp
int numberOfSubarrays(vector<int>& a, int k) {
    auto atMost = [&](int m) { if (m < 0) return 0;
        int l = 0, odd = 0, res = 0;
        for (int r = 0; r < (int)a.size(); ++r) { odd += a[r] & 1;
            while (odd > m) odd -= a[l++] & 1; res += r - l + 1; }
        return res; };
    return atMost(k) - atMost(k - 1);
}
```

### 193. Longest Substring with At Most Two Distinct · Medium
**Statement:** Longest substring with ≤2 distinct characters. (See #158 with k=2.)
**Key idea:** Sliding window of distinct count.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 158 with k = 2.
```

### 194. Grumpy Bookstore Owner · Medium
**Statement:** Maximize satisfied customers with one calm window of length X.
**Key idea:** Base satisfied + sliding-window max extra recovered.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxSatisfied(vector<int>& cust, vector<int>& grumpy, int X) {
    int base = 0, n = cust.size();
    for (int i = 0; i < n; ++i) if (!grumpy[i]) base += cust[i];
    int win = 0, best = 0;
    for (int i = 0; i < n; ++i) {
        if (grumpy[i]) win += cust[i];
        if (i >= X && grumpy[i-X]) win -= cust[i-X];
        best = max(best, win);
    }
    return base + best;
}
```

### 195. Maximum Points from Cards · Medium
**Statement:** Max sum picking k cards from either end.
**Key idea:** Minimize the sum of the middle window of size n-k.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxScore(vector<int>& a, int k) {
    int n = a.size(), total = accumulate(a.begin(), a.end(), 0);
    int win = n - k;
    if (win == 0) return total;
    int sum = 0; for (int i = 0; i < win; ++i) sum += a[i];
    int minWin = sum;
    for (int i = win; i < n; ++i) { sum += a[i] - a[i-win]; minWin = min(minWin, sum); }
    return total - minWin;
}
```

---

## Group 10 — Binary Search (18 problems: 196–213)

### 196. Binary Search · Easy
**Statement:** Find a target in a sorted array.
**Key idea:** Halve the range each step.
**Complexity:** Time O(log n), Space O(1).
```cpp
int search(vector<int>& a, int t) {
    int lo = 0, hi = a.size() - 1;
    while (lo <= hi) { int m = lo + (hi - lo) / 2;
        if (a[m] == t) return m; if (a[m] < t) lo = m + 1; else hi = m - 1; }
    return -1;
}
```

### 197. Search Insert Position · Easy
**Statement:** Index where target is or would be inserted.
**Key idea:** Lower-bound binary search.
**Complexity:** Time O(log n), Space O(1).
```cpp
int searchInsert(vector<int>& a, int t) {
    int lo = 0, hi = a.size();
    while (lo < hi) { int m = lo + (hi - lo) / 2; if (a[m] < t) lo = m + 1; else hi = m; }
    return lo;
}
```

### 198. First and Last Position · Medium
**Statement:** Find start and end index of a target value.
**Key idea:** Two binary searches (lower and upper bound).
**Complexity:** Time O(log n), Space O(1).
```cpp
vector<int> searchRange(vector<int>& a, int t) {
    auto lb = lower_bound(a.begin(), a.end(), t);
    if (lb == a.end() || *lb != t) return {-1, -1};
    auto ub = upper_bound(a.begin(), a.end(), t);
    return {(int)(lb - a.begin()), (int)(ub - a.begin() - 1)};
}
```

### 199. Search in Rotated Sorted Array · Medium
**Statement:** Search in a rotated array. (See #21.)
**Key idea:** Identify the sorted half.
**Complexity:** Time O(log n), Space O(1).
```cpp
// See problem 21.
```

### 200. Find Minimum in Rotated Sorted Array · Medium
**Statement:** Minimum of a rotated array. (See #20.)
**Key idea:** Compare mid to the right end.
**Complexity:** Time O(log n), Space O(1).
```cpp
// See problem 20.
```

### 201. Find Peak Element · Medium
**Statement:** Find any peak (greater than neighbors).
**Key idea:** Binary search toward the ascending side.
**Complexity:** Time O(log n), Space O(1).
```cpp
int findPeakElement(vector<int>& a) {
    int lo = 0, hi = a.size() - 1;
    while (lo < hi) { int m = lo + (hi - lo) / 2;
        if (a[m] < a[m+1]) lo = m + 1; else hi = m; }
    return lo;
}
```

### 202. Sqrt(x) · Easy
**Statement:** Integer square root of x.
**Key idea:** Binary search on the answer.
**Complexity:** Time O(log x), Space O(1).
```cpp
int mySqrt(int x) {
    long lo = 0, hi = x, ans = 0;
    while (lo <= hi) { long m = lo + (hi - lo) / 2;
        if (m * m <= x) { ans = m; lo = m + 1; } else hi = m - 1; }
    return ans;
}
```

### 203. Koko Eating Bananas · Medium
**Statement:** Minimum eating speed to finish within h hours.
**Key idea:** Binary search on speed; feasibility check via total hours.
**Complexity:** Time O(n log max), Space O(1).
```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    auto hours = [&](int k){ long t = 0; for (int p : piles) t += (p + k - 1) / k; return t; };
    while (lo < hi) { int m = lo + (hi - lo) / 2; if (hours(m) <= h) hi = m; else lo = m + 1; }
    return lo;
}
```

### 204. Capacity to Ship Packages Within D Days · Medium
**Statement:** Minimum ship capacity to deliver within D days.
**Key idea:** Binary search on capacity; greedy day count check.
**Complexity:** Time O(n log sum), Space O(1).
```cpp
int shipWithinDays(vector<int>& w, int D) {
    int lo = *max_element(w.begin(), w.end()), hi = accumulate(w.begin(), w.end(), 0);
    auto days = [&](int cap){ int d = 1, cur = 0; for (int x : w) { if (cur + x > cap) { ++d; cur = 0; } cur += x; } return d; };
    while (lo < hi) { int m = lo + (hi - lo) / 2; if (days(m) <= D) hi = m; else lo = m + 1; }
    return lo;
}
```

### 205. Median of Two Sorted Arrays · Hard
**Statement:** Median of two sorted arrays in O(log(m+n)).
**Key idea:** Binary search partition of the smaller array.
**Complexity:** Time O(log min(m,n)), Space O(1).
```cpp
double findMedianSortedArrays(vector<int>& A, vector<int>& B) {
    if (A.size() > B.size()) swap(A, B);
    int m = A.size(), n = B.size(), lo = 0, hi = m, half = (m + n + 1) / 2;
    while (lo <= hi) {
        int i = (lo + hi) / 2, j = half - i;
        int Al = i ? A[i-1] : INT_MIN, Ar = i < m ? A[i] : INT_MAX;
        int Bl = j ? B[j-1] : INT_MIN, Br = j < n ? B[j] : INT_MAX;
        if (Al <= Br && Bl <= Ar) {
            if ((m + n) % 2) return max(Al, Bl);
            return (max(Al, Bl) + min(Ar, Br)) / 2.0;
        } else if (Al > Br) hi = i - 1; else lo = i + 1;
    }
    return 0.0;
}
```

### 206. Search a 2D Matrix · Medium
**Statement:** Search a matrix where rows are sorted and each row starts after the previous ends.
**Key idea:** Treat as a flattened sorted array; binary search.
**Complexity:** Time O(log(mn)), Space O(1).
```cpp
bool searchMatrix(vector<vector<int>>& mat, int t) {
    int R = mat.size(), C = mat[0].size(), lo = 0, hi = R * C - 1;
    while (lo <= hi) { int m = lo + (hi - lo) / 2, v = mat[m / C][m % C];
        if (v == t) return true; if (v < t) lo = m + 1; else hi = m - 1; }
    return false;
}
```

### 207. Search a 2D Matrix II · Medium
**Statement:** Search a matrix sorted by rows and columns.
**Key idea:** Start at top-right; move left/down.
**Complexity:** Time O(m+n), Space O(1).
```cpp
bool searchMatrixII(vector<vector<int>>& mat, int t) {
    int r = 0, c = mat[0].size() - 1;
    while (r < (int)mat.size() && c >= 0) {
        if (mat[r][c] == t) return true;
        if (mat[r][c] > t) --c; else ++r;
    }
    return false;
}
```

### 208. Find K Closest Elements · Medium
**Statement:** Find k elements closest to x in a sorted array.
**Key idea:** Binary search the left boundary of the k-length window.
**Complexity:** Time O(log n + k), Space O(1).
```cpp
vector<int> findClosestElements(vector<int>& a, int k, int x) {
    int lo = 0, hi = a.size() - k;
    while (lo < hi) { int m = lo + (hi - lo) / 2;
        if (x - a[m] > a[m+k] - x) lo = m + 1; else hi = m; }
    return vector<int>(a.begin() + lo, a.begin() + lo + k);
}
```

### 209. Split Array Largest Sum · Hard
**Statement:** Split into m subarrays minimizing the largest subarray sum.
**Key idea:** Binary search the answer; greedy feasibility check.
**Complexity:** Time O(n log sum), Space O(1).
```cpp
int splitArray(vector<int>& a, int m) {
    int lo = *max_element(a.begin(), a.end()), hi = accumulate(a.begin(), a.end(), 0);
    auto parts = [&](int cap){ int p = 1, cur = 0; for (int x : a) { if (cur + x > cap) { ++p; cur = 0; } cur += x; } return p; };
    while (lo < hi) { int mid = lo + (hi - lo) / 2; if (parts(mid) <= m) hi = mid; else lo = mid + 1; }
    return lo;
}
```

### 210. Time Based Key-Value Store · Medium
**Statement:** Store values by timestamp; get the latest ≤ query time.
**Key idea:** Per-key sorted list; binary search timestamp.
**Complexity:** set O(1), get O(log n), Space O(n).
```cpp
class TimeMap {
    unordered_map<string, vector<pair<int,string>>> m;
public:
    void set(string key, string val, int ts) { m[key].push_back({ts, val}); }
    string get(string key, int ts) {
        auto& v = m[key];
        int lo = 0, hi = v.size(); // first > ts
        while (lo < hi) { int mid = lo + (hi - lo) / 2; if (v[mid].first <= ts) lo = mid + 1; else hi = mid; }
        return lo == 0 ? "" : v[lo-1].second;
    }
};
```

### 211. Find the Duplicate Number · Medium
**Statement:** Find the duplicate in [1..n] without modifying the array.
**Key idea:** Binary search on value counting elements ≤ mid (or Floyd's cycle).
**Complexity:** Time O(n log n), Space O(1).
```cpp
int findDuplicate(vector<int>& a) {
    int lo = 1, hi = a.size() - 1;
    while (lo < hi) { int m = lo + (hi - lo) / 2;
        int cnt = 0; for (int x : a) if (x <= m) ++cnt;
        if (cnt > m) hi = m; else lo = m + 1; }
    return lo;
}
```

### 212. Peak Index in a Mountain Array · Medium
**Statement:** Find the peak index of a mountain array.
**Key idea:** Binary search toward the increasing side. (Like #201.)
**Complexity:** Time O(log n), Space O(1).
```cpp
int peakIndexInMountainArray(vector<int>& a) {
    int lo = 0, hi = a.size() - 1;
    while (lo < hi) { int m = lo + (hi - lo) / 2; if (a[m] < a[m+1]) lo = m + 1; else hi = m; }
    return lo;
}
```

### 213. Minimum in Rotated Sorted Array II (duplicates) · Hard
**Statement:** Minimum of a rotated array that may contain duplicates.
**Key idea:** Binary search; on ties, shrink the high end by one.
**Complexity:** Time O(log n) avg, O(n) worst, Space O(1).
```cpp
int findMinDup(vector<int>& a) {
    int lo = 0, hi = a.size() - 1;
    while (lo < hi) { int m = lo + (hi - lo) / 2;
        if (a[m] > a[hi]) lo = m + 1;
        else if (a[m] < a[hi]) hi = m;
        else --hi; }
    return a[lo];
}
```

---

## Group 11 — Recursion & Backtracking (19 problems: 214–232)

### 214. Subsets · Medium
**Statement:** Generate all subsets of a distinct-element array.
**Key idea:** DFS include/exclude each element.
**Complexity:** Time O(n·2ⁿ), Space O(n).
```cpp
vector<vector<int>> subsets(vector<int>& a) {
    vector<vector<int>> res; vector<int> cur;
    function<void(int)> dfs = [&](int i) {
        if (i == (int)a.size()) { res.push_back(cur); return; }
        dfs(i + 1);
        cur.push_back(a[i]); dfs(i + 1); cur.pop_back();
    };
    dfs(0); return res;
}
```

### 215. Subsets II (duplicates) · Medium
**Statement:** Generate unique subsets when duplicates exist.
**Key idea:** Sort; skip duplicate siblings at each level.
**Complexity:** Time O(n·2ⁿ), Space O(n).
```cpp
vector<vector<int>> subsetsWithDup(vector<int>& a) {
    sort(a.begin(), a.end()); vector<vector<int>> res; vector<int> cur;
    function<void(int)> dfs = [&](int start) {
        res.push_back(cur);
        for (int i = start; i < (int)a.size(); ++i) {
            if (i > start && a[i] == a[i-1]) continue;
            cur.push_back(a[i]); dfs(i + 1); cur.pop_back();
        }
    };
    dfs(0); return res;
}
```

### 216. Permutations · Medium
**Statement:** Generate all permutations of distinct integers.
**Key idea:** Swap-based DFS or used-array backtracking.
**Complexity:** Time O(n·n!), Space O(n).
```cpp
vector<vector<int>> permute(vector<int>& a) {
    vector<vector<int>> res;
    function<void(int)> dfs = [&](int i) {
        if (i == (int)a.size()) { res.push_back(a); return; }
        for (int j = i; j < (int)a.size(); ++j) { swap(a[i], a[j]); dfs(i + 1); swap(a[i], a[j]); }
    };
    dfs(0); return res;
}
```

### 217. Permutations II (duplicates) · Medium
**Statement:** Unique permutations with duplicate values.
**Key idea:** Sort; used array skipping equal unused duplicates.
**Complexity:** Time O(n·n!), Space O(n).
```cpp
vector<vector<int>> permuteUnique(vector<int>& a) {
    sort(a.begin(), a.end()); vector<vector<int>> res; vector<int> cur; vector<bool> used(a.size());
    function<void()> dfs = [&]() {
        if (cur.size() == a.size()) { res.push_back(cur); return; }
        for (int i = 0; i < (int)a.size(); ++i) {
            if (used[i] || (i && a[i] == a[i-1] && !used[i-1])) continue;
            used[i] = true; cur.push_back(a[i]); dfs(); cur.pop_back(); used[i] = false;
        }
    };
    dfs(); return res;
}
```

### 218. Combinations · Medium
**Statement:** All k-combinations of numbers 1..n.
**Key idea:** DFS choosing increasing numbers.
**Complexity:** Time O(k·C(n,k)), Space O(k).
```cpp
vector<vector<int>> combine(int n, int k) {
    vector<vector<int>> res; vector<int> cur;
    function<void(int)> dfs = [&](int start) {
        if ((int)cur.size() == k) { res.push_back(cur); return; }
        for (int i = start; i <= n; ++i) { cur.push_back(i); dfs(i + 1); cur.pop_back(); }
    };
    dfs(1); return res;
}
```

### 219. Combination Sum · Medium
**Statement:** All combinations (reuse allowed) summing to target.
**Key idea:** DFS with the same index reusable, subtract from target.
**Complexity:** Time O(exponential), Space O(target).
```cpp
vector<vector<int>> combinationSum(vector<int>& c, int target) {
    vector<vector<int>> res; vector<int> cur;
    function<void(int,int)> dfs = [&](int start, int rem) {
        if (rem == 0) { res.push_back(cur); return; }
        for (int i = start; i < (int)c.size(); ++i) if (c[i] <= rem) {
            cur.push_back(c[i]); dfs(i, rem - c[i]); cur.pop_back();
        }
    };
    dfs(0, target); return res;
}
```

### 220. Combination Sum II · Medium
**Statement:** Combinations with each number used once, no duplicate sets.
**Key idea:** Sort; skip duplicate siblings; advance index.
**Complexity:** Time O(exponential), Space O(target).
```cpp
vector<vector<int>> combinationSum2(vector<int>& c, int target) {
    sort(c.begin(), c.end()); vector<vector<int>> res; vector<int> cur;
    function<void(int,int)> dfs = [&](int start, int rem) {
        if (rem == 0) { res.push_back(cur); return; }
        for (int i = start; i < (int)c.size() && c[i] <= rem; ++i) {
            if (i > start && c[i] == c[i-1]) continue;
            cur.push_back(c[i]); dfs(i + 1, rem - c[i]); cur.pop_back();
        }
    };
    dfs(0, target); return res;
}
```

### 221. Generate Parentheses · Medium
**Statement:** Generate all valid combinations of n pairs of parentheses.
**Key idea:** DFS tracking open/close counts within bounds.
**Complexity:** Time O(Catalan(n)), Space O(n).
```cpp
vector<string> generateParenthesis(int n) {
    vector<string> res; string cur;
    function<void(int,int)> dfs = [&](int open, int close) {
        if ((int)cur.size() == 2 * n) { res.push_back(cur); return; }
        if (open < n) { cur.push_back('('); dfs(open + 1, close); cur.pop_back(); }
        if (close < open) { cur.push_back(')'); dfs(open, close + 1); cur.pop_back(); }
    };
    dfs(0, 0); return res;
}
```

### 222. Letter Combinations of a Phone Number · Medium
**Statement:** All letter combinations for a digit string.
**Key idea:** DFS over each digit's mapped letters.
**Complexity:** Time O(4ⁿ), Space O(n).
```cpp
vector<string> letterCombinations(string digits) {
    if (digits.empty()) return {};
    vector<string> map = {"","","abc","def","ghi","jkl","mno","pqrs","tuv","wxyz"};
    vector<string> res; string cur;
    function<void(int)> dfs = [&](int i) {
        if (i == (int)digits.size()) { res.push_back(cur); return; }
        for (char c : map[digits[i]-'0']) { cur.push_back(c); dfs(i + 1); cur.pop_back(); }
    };
    dfs(0); return res;
}
```

### 223. Word Search · Medium
**Statement:** Does a word exist in a grid? (See #123.)
**Key idea:** DFS with backtracking.
**Complexity:** Time O(mn·4^L), Space O(L).
```cpp
// See problem 123.
```

### 224. N-Queens · Hard
**Statement:** Place n queens so none attack each other; return all solutions.
**Key idea:** Backtrack column by column with diagonal sets.
**Complexity:** Time O(n!), Space O(n).
```cpp
vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> res; vector<int> pos(n);
    vector<bool> col(n), d1(2*n), d2(2*n);
    function<void(int)> dfs = [&](int r) {
        if (r == n) { vector<string> board(n, string(n, '.'));
            for (int i = 0; i < n; ++i) board[i][pos[i]] = 'Q'; res.push_back(board); return; }
        for (int c = 0; c < n; ++c) if (!col[c] && !d1[r+c] && !d2[r-c+n]) {
            col[c] = d1[r+c] = d2[r-c+n] = true; pos[r] = c; dfs(r + 1);
            col[c] = d1[r+c] = d2[r-c+n] = false;
        }
    };
    dfs(0); return res;
}
```

### 225. Sudoku Solver · Hard
**Statement:** Fill a Sudoku board.
**Key idea:** Backtracking; try digits validating row/col/box.
**Complexity:** Time O(9^(empty)), Space O(1).
```cpp
bool solveSudoku(vector<vector<char>>& b) {
    auto ok = [&](int r, int c, char v) {
        for (int i = 0; i < 9; ++i) {
            if (b[r][i] == v || b[i][c] == v) return false;
            if (b[3*(r/3)+i/3][3*(c/3)+i%3] == v) return false;
        }
        return true;
    };
    for (int r = 0; r < 9; ++r) for (int c = 0; c < 9; ++c) if (b[r][c] == '.') {
        for (char v = '1'; v <= '9'; ++v) if (ok(r, c, v)) {
            b[r][c] = v; if (solveSudoku(b)) return true; b[r][c] = '.';
        }
        return false;
    }
    return true;
}
```

### 226. Palindrome Partitioning · Medium
**Statement:** Partition a string so every part is a palindrome.
**Key idea:** DFS partition points, checking palindrome prefixes.
**Complexity:** Time O(n·2ⁿ), Space O(n).
```cpp
vector<vector<string>> partition(string s) {
    vector<vector<string>> res; vector<string> cur;
    auto isPal = [](const string& x, int l, int r){ while (l < r) if (x[l++] != x[r--]) return false; return true; };
    function<void(int)> dfs = [&](int start) {
        if (start == (int)s.size()) { res.push_back(cur); return; }
        for (int end = start; end < (int)s.size(); ++end) if (isPal(s, start, end)) {
            cur.push_back(s.substr(start, end - start + 1)); dfs(end + 1); cur.pop_back();
        }
    };
    dfs(0); return res;
}
```

### 227. Restore IP Addresses · Medium
**Statement:** All valid IP addresses from a digit string.
**Key idea:** DFS placing 4 segments of 1–3 digits, validating each.
**Complexity:** Time O(1) (bounded), Space O(1).
```cpp
vector<string> restoreIpAddresses(string s) {
    vector<string> res;
    function<void(int,int,string)> dfs = [&](int start, int seg, string cur) {
        if (seg == 4) { if (start == (int)s.size()) res.push_back(cur.substr(1)); return; }
        for (int len = 1; len <= 3 && start + len <= (int)s.size(); ++len) {
            string part = s.substr(start, len);
            if ((len > 1 && part[0] == '0') || stoi(part) > 255) break;
            dfs(start + len, seg + 1, cur + "." + part);
        }
    };
    dfs(0, 0, ""); return res;
}
```

### 228. Word Break II · Hard
**Statement:** Return all sentences formed by breaking s using a dictionary.
**Key idea:** DFS with memoization mapping start index to sentences.
**Complexity:** Time O(exponential), Space O(n·results).
```cpp
vector<string> wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    unordered_map<int, vector<string>> memo;
    function<vector<string>(int)> dfs = [&](int start) -> vector<string> {
        if (memo.count(start)) return memo[start];
        vector<string> res;
        if (start == (int)s.size()) { res.push_back(""); return res; }
        for (int end = start + 1; end <= (int)s.size(); ++end) {
            string w = s.substr(start, end - start);
            if (dict.count(w)) for (auto& sub : dfs(end))
                res.push_back(w + (sub.empty() ? "" : " " + sub));
        }
        return memo[start] = res;
    };
    return dfs(0);
}
```

### 229. Combination Sum III · Medium
**Statement:** k numbers from 1..9 summing to n, each used once.
**Key idea:** DFS with count and remaining-sum bounds.
**Complexity:** Time O(C(9,k)), Space O(k).
```cpp
vector<vector<int>> combinationSum3(int k, int n) {
    vector<vector<int>> res; vector<int> cur;
    function<void(int,int)> dfs = [&](int start, int rem) {
        if ((int)cur.size() == k) { if (rem == 0) res.push_back(cur); return; }
        for (int i = start; i <= 9 && i <= rem; ++i) { cur.push_back(i); dfs(i + 1, rem - i); cur.pop_back(); }
    };
    dfs(1, n); return res;
}
```

### 230. Gray Code · Medium
**Statement:** Generate an n-bit Gray code sequence.
**Key idea:** Reflect-and-prefix, or formula `i ^ (i>>1)`.
**Complexity:** Time O(2ⁿ), Space O(2ⁿ).
```cpp
vector<int> grayCode(int n) {
    vector<int> res;
    for (int i = 0; i < (1 << n); ++i) res.push_back(i ^ (i >> 1));
    return res;
}
```

### 231. Beautiful Arrangement · Medium
**Statement:** Count permutations where position divisibility holds.
**Key idea:** Backtracking placing valid numbers per position.
**Complexity:** Time O(k) where k ≤ n!, Space O(n).
```cpp
int countArrangement(int n) {
    vector<bool> used(n + 1); int cnt = 0;
    function<void(int)> dfs = [&](int pos) {
        if (pos > n) { ++cnt; return; }
        for (int i = 1; i <= n; ++i) if (!used[i] && (i % pos == 0 || pos % i == 0)) {
            used[i] = true; dfs(pos + 1); used[i] = false;
        }
    };
    dfs(1); return cnt;
}
```

### 232. Matchsticks to Square · Medium
**Statement:** Can matchsticks form a square (partition into 4 equal sums)?
**Key idea:** Backtracking filling 4 sides; prune with sorting.
**Complexity:** Time O(4ⁿ), Space O(n).
```cpp
bool makesquare(vector<int>& m) {
    int total = accumulate(m.begin(), m.end(), 0);
    if (total % 4) return false;
    int side = total / 4;
    sort(m.rbegin(), m.rend());
    vector<int> sides(4, 0);
    function<bool(int)> dfs = [&](int i) -> bool {
        if (i == (int)m.size()) return true;
        for (int s = 0; s < 4; ++s) {
            if (sides[s] + m[i] <= side) { sides[s] += m[i]; if (dfs(i + 1)) return true; sides[s] -= m[i]; }
            if (sides[s] == 0) break;
        }
        return false;
    };
    return dfs(0);
}
```

---

## Group 12 — Greedy (16 problems: 233–248)

### 233. Jump Game · Medium
**Statement:** Can you reach the last index given max jump lengths?
**Key idea:** Track the furthest reachable index greedily.
**Complexity:** Time O(n), Space O(1).
```cpp
bool canJump(vector<int>& a) {
    int reach = 0;
    for (int i = 0; i < (int)a.size(); ++i) { if (i > reach) return false; reach = max(reach, i + a[i]); }
    return true;
}
```

### 234. Jump Game II · Medium
**Statement:** Minimum jumps to reach the last index.
**Key idea:** BFS-like levels: extend the current jump's range.
**Complexity:** Time O(n), Space O(1).
```cpp
int jump(vector<int>& a) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < (int)a.size() - 1; ++i) {
        farthest = max(farthest, i + a[i]);
        if (i == curEnd) { ++jumps; curEnd = farthest; }
    }
    return jumps;
}
```

### 235. Gas Station · Medium
**Statement:** Find the start index to complete a circular route.
**Key idea:** If total gas ≥ cost, the unique start is after the last deficit.
**Complexity:** Time O(n), Space O(1).
```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < (int)gas.size(); ++i) {
        int diff = gas[i] - cost[i]; total += diff; tank += diff;
        if (tank < 0) { start = i + 1; tank = 0; }
    }
    return total >= 0 ? start : -1;
}
```

### 236. Assign Cookies · Easy
**Statement:** Maximize content children with cookie sizes.
**Key idea:** Sort both; greedily give the smallest sufficient cookie.
**Complexity:** Time O(n log n), Space O(1).
```cpp
int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end()); sort(s.begin(), s.end());
    int i = 0, j = 0;
    while (i < (int)g.size() && j < (int)s.size()) { if (s[j] >= g[i]) ++i; ++j; }
    return i;
}
```

### 237. Non-overlapping Intervals · Medium
**Statement:** Minimum intervals to remove to make the rest non-overlapping.
**Key idea:** Sort by end; greedily keep the earliest-ending intervals.
**Complexity:** Time O(n log n), Space O(1).
```cpp
int eraseOverlapIntervals(vector<vector<int>>& v) {
    sort(v.begin(), v.end(), [](auto& a, auto& b){ return a[1] < b[1]; });
    int end = INT_MIN, removed = 0;
    for (auto& iv : v) { if (iv[0] >= end) end = iv[1]; else ++removed; }
    return removed;
}
```

### 238. Minimum Number of Arrows to Burst Balloons · Medium
**Statement:** Minimum arrows to burst all intervals.
**Key idea:** Sort by end; shoot at each end, skip covered balloons.
**Complexity:** Time O(n log n), Space O(1).
```cpp
int findMinArrowShots(vector<vector<int>>& pts) {
    sort(pts.begin(), pts.end(), [](auto& a, auto& b){ return a[1] < b[1]; });
    int arrows = 0; long end = LONG_MIN;
    for (auto& p : pts) if (p[0] > end) { ++arrows; end = p[1]; }
    return arrows;
}
```

### 239. Merge Intervals · Medium
**Statement:** Merge overlapping intervals. (See #9.)
**Key idea:** Sort by start; extend last.
**Complexity:** Time O(n log n), Space O(n).
```cpp
// See problem 9.
```

### 240. Partition Labels · Medium
**Statement:** Partition so each letter is in one part. (See #175.)
**Key idea:** Track last occurrence.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 175.
```

### 241. Task Scheduler · Medium
**Statement:** Minimum intervals with cooldown. (See #138.)
**Key idea:** Greedy fill of idle slots.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 138.
```

### 242. Queue Reconstruction by Height · Medium
**Statement:** Reconstruct a queue from (height, count-taller-in-front) pairs.
**Key idea:** Sort by height desc, count asc; insert at index = count.
**Complexity:** Time O(n²), Space O(n).
```cpp
vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
    sort(people.begin(), people.end(), [](auto& a, auto& b){
        return a[0] != b[0] ? a[0] > b[0] : a[1] < b[1]; });
    vector<vector<int>> res;
    for (auto& p : people) res.insert(res.begin() + p[1], p);
    return res;
}
```

### 243. Candy · Hard
**Statement:** Minimum candies so higher-rated neighbors get more.
**Key idea:** Two passes (left-to-right, right-to-left) taking the max.
**Complexity:** Time O(n), Space O(n).
```cpp
int candy(vector<int>& r) {
    int n = r.size(); vector<int> c(n, 1);
    for (int i = 1; i < n; ++i) if (r[i] > r[i-1]) c[i] = c[i-1] + 1;
    for (int i = n - 2; i >= 0; --i) if (r[i] > r[i+1]) c[i] = max(c[i], c[i+1] + 1);
    return accumulate(c.begin(), c.end(), 0);
}
```

### 244. Best Time to Buy and Sell Stock II · Medium
**Statement:** Maximize profit with unlimited transactions.
**Key idea:** Sum every positive daily gain.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxProfitII(vector<int>& p) {
    int profit = 0;
    for (int i = 1; i < (int)p.size(); ++i) if (p[i] > p[i-1]) profit += p[i] - p[i-1];
    return profit;
}
```

### 245. Lemonade Change · Easy
**Statement:** Can you give correct change with $5/$10/$20 bills?
**Key idea:** Greedily prefer giving a $10 before two $5s.
**Complexity:** Time O(n), Space O(1).
```cpp
bool lemonadeChange(vector<int>& bills) {
    int five = 0, ten = 0;
    for (int b : bills) {
        if (b == 5) ++five;
        else if (b == 10) { if (!five) return false; --five; ++ten; }
        else { if (ten && five) { --ten; --five; } else if (five >= 3) five -= 3; else return false; }
    }
    return true;
}
```

### 246. Hand of Straights · Medium
**Statement:** Can cards be grouped into consecutive runs of size W?
**Key idea:** Count values (ordered map); greedily form runs from the smallest.
**Complexity:** Time O(n log n), Space O(n).
```cpp
bool isNStraightHand(vector<int>& hand, int W) {
    if (hand.size() % W) return false;
    map<int,int> cnt; for (int x : hand) cnt[x]++;
    for (auto& [card, c] : cnt) {
        if (c > 0) { int need = c;
            for (int k = 0; k < W; ++k) { if (cnt[card + k] < need) return false; cnt[card + k] -= need; } }
    }
    return true;
}
```

### 247. Jump Game VII / Reorganize (greedy variant) — Two City Scheduling · Medium
**Statement:** Send n people to two cities minimizing total cost.
**Key idea:** Sort by cost difference (cityA - cityB); first half to A.
**Complexity:** Time O(n log n), Space O(1).
```cpp
int twoCitySchedCost(vector<vector<int>>& costs) {
    sort(costs.begin(), costs.end(), [](auto& a, auto& b){ return a[0]-a[1] < b[0]-b[1]; });
    int n = costs.size() / 2, total = 0;
    for (int i = 0; i < (int)costs.size(); ++i) total += i < n ? costs[i][0] : costs[i][1];
    return total;
}
```

### 248. Minimum Deletions to Make Character Frequencies Unique · Medium
**Statement:** Delete minimum chars so all frequencies are distinct.
**Key idea:** Sort counts desc; reduce each to below the previously used value.
**Complexity:** Time O(n), Space O(1).
```cpp
int minDeletions(string s) {
    array<int,26> cnt{}; for (char c : s) cnt[c-'a']++;
    unordered_set<int> used; int del = 0;
    for (int c : cnt) { while (c > 0 && used.count(c)) { --c; ++del; } used.insert(c); }
    return del;
}
```

---

## Group 13 — Dynamic Programming (30 problems: 249–278)

### 249. Climbing Stairs · Easy
**Statement:** Number of ways to climb n stairs taking 1 or 2 steps.
**Key idea:** Fibonacci recurrence `dp[i]=dp[i-1]+dp[i-2]`.
**Complexity:** Time O(n), Space O(1).
```cpp
int climbStairs(int n) {
    int a = 1, b = 1;
    for (int i = 2; i <= n; ++i) { int c = a + b; a = b; b = c; }
    return b;
}
```

### 250. House Robber · Medium
**Statement:** Max sum of non-adjacent elements.
**Key idea:** `dp[i] = max(dp[i-1], dp[i-2] + a[i])`.
**Complexity:** Time O(n), Space O(1).
```cpp
int rob(vector<int>& a) {
    int prev = 0, cur = 0;
    for (int x : a) { int tmp = max(cur, prev + x); prev = cur; cur = tmp; }
    return cur;
}
```

### 251. House Robber II (circular) · Medium
**Statement:** House Robber where houses form a circle.
**Key idea:** Max of robbing [0..n-2] or [1..n-1].
**Complexity:** Time O(n), Space O(1).
```cpp
int robLine(vector<int>& a, int l, int r) {
    int prev = 0, cur = 0;
    for (int i = l; i <= r; ++i) { int t = max(cur, prev + a[i]); prev = cur; cur = t; }
    return cur;
}
int robII(vector<int>& a) {
    int n = a.size(); if (n == 1) return a[0];
    return max(robLine(a, 0, n - 2), robLine(a, 1, n - 1));
}
```

### 252. Coin Change (min coins) · Medium
**Statement:** Fewest coins to make an amount.
**Key idea:** `dp[x] = min over coins of dp[x-coin]+1`.
**Complexity:** Time O(amount·coins), Space O(amount).
```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, amount + 1); dp[0] = 0;
    for (int x = 1; x <= amount; ++x) for (int c : coins) if (c <= x) dp[x] = min(dp[x], dp[x-c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

### 253. Coin Change II (number of ways) · Medium
**Statement:** Number of combinations making an amount.
**Key idea:** Unbounded knapsack counting; iterate coins outer.
**Complexity:** Time O(amount·coins), Space O(amount).
```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0); dp[0] = 1;
    for (int c : coins) for (int x = c; x <= amount; ++x) dp[x] += dp[x-c];
    return dp[amount];
}
```

### 254. Longest Increasing Subsequence · Medium
**Statement:** Length of the longest strictly increasing subsequence.
**Key idea:** Patience sorting: binary-search a tails array.
**Complexity:** Time O(n log n), Space O(n).
```cpp
int lengthOfLIS(vector<int>& a) {
    vector<int> tails;
    for (int x : a) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x); else *it = x;
    }
    return tails.size();
}
```

### 255. Longest Common Subsequence · Medium
**Statement:** Length of the LCS of two strings.
**Key idea:** 2D DP: match → diagonal+1, else max of neighbors.
**Complexity:** Time O(mn), Space O(mn).
```cpp
int longestCommonSubsequence(string a, string b) {
    int m = a.size(), n = b.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; ++i) for (int j = 1; j <= n; ++j)
        dp[i][j] = a[i-1] == b[j-1] ? dp[i-1][j-1] + 1 : max(dp[i-1][j], dp[i][j-1]);
    return dp[m][n];
}
```

### 256. Edit Distance · Hard
**Statement:** Minimum insert/delete/replace to convert one string to another.
**Key idea:** 2D DP over prefixes; match → diagonal, else 1+min of three.
**Complexity:** Time O(mn), Space O(mn).
```cpp
int minDistance(string a, string b) {
    int m = a.size(), n = b.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    for (int i = 0; i <= m; ++i) dp[i][0] = i;
    for (int j = 0; j <= n; ++j) dp[0][j] = j;
    for (int i = 1; i <= m; ++i) for (int j = 1; j <= n; ++j)
        dp[i][j] = a[i-1] == b[j-1] ? dp[i-1][j-1]
                                    : 1 + min({dp[i-1][j], dp[i][j-1], dp[i-1][j-1]});
    return dp[m][n];
}
```

### 257. 0/1 Knapsack · Medium
**Statement:** Maximize value within capacity, each item once.
**Key idea:** 1D DP iterating capacity in reverse.
**Complexity:** Time O(nW), Space O(W).
```cpp
int knapsack(vector<int>& wt, vector<int>& val, int W) {
    vector<int> dp(W + 1, 0);
    for (int i = 0; i < (int)wt.size(); ++i)
        for (int w = W; w >= wt[i]; --w) dp[w] = max(dp[w], dp[w-wt[i]] + val[i]);
    return dp[W];
}
```

### 258. Partition Equal Subset Sum · Medium
**Statement:** Can the array split into two equal-sum subsets?
**Key idea:** Subset-sum DP for total/2 (boolean knapsack).
**Complexity:** Time O(n·sum), Space O(sum).
```cpp
bool canPartition(vector<int>& a) {
    int sum = accumulate(a.begin(), a.end(), 0);
    if (sum % 2) return false;
    int target = sum / 2;
    vector<bool> dp(target + 1, false); dp[0] = true;
    for (int x : a) for (int s = target; s >= x; --s) dp[s] = dp[s] || dp[s-x];
    return dp[target];
}
```

### 259. Target Sum · Medium
**Statement:** Ways to assign +/- to reach a target.
**Key idea:** Transform to a subset-sum counting problem.
**Complexity:** Time O(n·sum), Space O(sum).
```cpp
int findTargetSumWays(vector<int>& a, int target) {
    int sum = accumulate(a.begin(), a.end(), 0);
    if (abs(target) > sum || (sum + target) % 2) return 0;
    int s = (sum + target) / 2;
    vector<int> dp(s + 1, 0); dp[0] = 1;
    for (int x : a) for (int j = s; j >= x; --j) dp[j] += dp[j-x];
    return dp[s];
}
```

### 260. Word Break · Medium
**Statement:** Can s be segmented into dictionary words?
**Key idea:** `dp[i]` true if some `dp[j]` and `s[j..i]` in dict.
**Complexity:** Time O(n²), Space O(n).
```cpp
bool wordBreak(string s, vector<string>& dict) {
    unordered_set<string> w(dict.begin(), dict.end());
    vector<bool> dp(s.size() + 1, false); dp[0] = true;
    for (int i = 1; i <= (int)s.size(); ++i)
        for (int j = 0; j < i; ++j)
            if (dp[j] && w.count(s.substr(j, i - j))) { dp[i] = true; break; }
    return dp.back();
}
```

### 261. Decode Ways · Medium
**Statement:** Count decodings of a digit string (A=1..Z=26).
**Key idea:** DP: add one-digit and valid two-digit decodings.
**Complexity:** Time O(n), Space O(1).
```cpp
int numDecodings(string s) {
    if (s.empty() || s[0] == '0') return 0;
    int prev2 = 1, prev1 = 1;
    for (int i = 1; i < (int)s.size(); ++i) {
        int cur = 0;
        if (s[i] != '0') cur += prev1;
        int two = (s[i-1] - '0') * 10 + (s[i] - '0');
        if (two >= 10 && two <= 26) cur += prev2;
        prev2 = prev1; prev1 = cur;
    }
    return prev1;
}
```

### 262. Unique Paths · Medium
**Statement:** Number of paths in an m×n grid moving right/down.
**Key idea:** DP grid `dp[i][j]=dp[i-1][j]+dp[i][j-1]`.
**Complexity:** Time O(mn), Space O(n).
```cpp
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);
    for (int i = 1; i < m; ++i) for (int j = 1; j < n; ++j) dp[j] += dp[j-1];
    return dp[n-1];
}
```

### 263. Unique Paths II (obstacles) · Medium
**Statement:** Grid paths with obstacles.
**Key idea:** Same DP but zero out obstacle cells.
**Complexity:** Time O(mn), Space O(n).
```cpp
int uniquePathsWithObstacles(vector<vector<int>>& g) {
    int n = g[0].size(); vector<long> dp(n, 0); dp[0] = 1;
    for (auto& row : g) for (int j = 0; j < n; ++j) {
        if (row[j]) dp[j] = 0;
        else if (j) dp[j] += dp[j-1];
    }
    return dp[n-1];
}
```

### 264. Minimum Path Sum · Medium
**Statement:** Minimum sum path from top-left to bottom-right.
**Key idea:** DP accumulating min of top/left.
**Complexity:** Time O(mn), Space O(n).
```cpp
int minPathSum(vector<vector<int>>& g) {
    int m = g.size(), n = g[0].size();
    vector<int> dp(n, INT_MAX); dp[0] = 0;
    for (int i = 0; i < m; ++i) for (int j = 0; j < n; ++j) {
        if (j) dp[j] = min(dp[j], dp[j-1]);
        dp[j] += g[i][j];
    }
    return dp[n-1];
}
```

### 265. Maximal Square · Medium
**Statement:** Largest square of 1s in a binary matrix.
**Key idea:** `dp[i][j]=min(top,left,diag)+1` at each 1.
**Complexity:** Time O(mn), Space O(n).
```cpp
int maximalSquare(vector<vector<char>>& m) {
    int R = m.size(), C = m[0].size(); vector<int> dp(C + 1, 0); int best = 0, prev = 0;
    for (int i = 1; i <= R; ++i) { prev = 0;
        for (int j = 1; j <= C; ++j) {
            int tmp = dp[j];
            if (m[i-1][j-1] == '1') { dp[j] = min({dp[j], dp[j-1], prev}) + 1; best = max(best, dp[j]); }
            else dp[j] = 0;
            prev = tmp;
        } }
    return best * best;
}
```

### 266. Best Time to Buy and Sell Stock with Cooldown · Medium
**Statement:** Max profit with a one-day cooldown after selling.
**Key idea:** State machine: hold / sold / rest.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxProfitCooldown(vector<int>& p) {
    int hold = INT_MIN, sold = 0, rest = 0;
    for (int x : p) {
        int prevSold = sold;
        sold = hold + x;
        hold = max(hold, rest - x);
        rest = max(rest, prevSold);
    }
    return max(sold, rest);
}
```

### 267. Best Time to Buy/Sell Stock III (2 transactions) · Hard
**Statement:** Max profit with at most two transactions.
**Key idea:** Track buy1/sell1/buy2/sell2 states.
**Complexity:** Time O(n), Space O(1).
```cpp
int maxProfitIII(vector<int>& p) {
    int buy1 = INT_MIN, sell1 = 0, buy2 = INT_MIN, sell2 = 0;
    for (int x : p) {
        buy1 = max(buy1, -x);
        sell1 = max(sell1, buy1 + x);
        buy2 = max(buy2, sell1 - x);
        sell2 = max(sell2, buy2 + x);
    }
    return sell2;
}
```

### 268. Longest Palindromic Subsequence · Medium
**Statement:** Length of the longest palindromic subsequence.
**Key idea:** DP on substrings; equal ends add 2.
**Complexity:** Time O(n²), Space O(n²).
```cpp
int longestPalindromeSubseq(string s) {
    int n = s.size(); vector<vector<int>> dp(n, vector<int>(n, 0));
    for (int i = n - 1; i >= 0; --i) { dp[i][i] = 1;
        for (int j = i + 1; j < n; ++j)
            dp[i][j] = s[i] == s[j] ? dp[i+1][j-1] + 2 : max(dp[i+1][j], dp[i][j-1]);
    }
    return dp[0][n-1];
}
```

### 269. Palindromic Substrings (count) · Medium
**Statement:** Count palindromic substrings.
**Key idea:** Expand around each center.
**Complexity:** Time O(n²), Space O(1).
```cpp
int countSubstrings(string s) {
    int n = s.size(), cnt = 0;
    auto expand = [&](int l, int r){ while (l >= 0 && r < n && s[l] == s[r]) { ++cnt; --l; ++r; } };
    for (int i = 0; i < n; ++i) { expand(i, i); expand(i, i + 1); }
    return cnt;
}
```

### 270. Word Break (DP) · Medium
**Statement:** Segment s into dictionary words. (See #260.)
**Key idea:** Prefix DP.
**Complexity:** Time O(n²), Space O(n).
```cpp
// See problem 260.
```

### 271. Maximum Subarray (DP view) · Medium
**Statement:** Largest contiguous sum. (See #3.)
**Key idea:** Kadane DP.
**Complexity:** Time O(n), Space O(1).
```cpp
// See problem 3.
```

### 272. Number of Longest Increasing Subsequences · Medium
**Statement:** Count of LIS of maximum length.
**Key idea:** DP tracking length and count per index.
**Complexity:** Time O(n²), Space O(n).
```cpp
int findNumberOfLIS(vector<int>& a) {
    int n = a.size(), maxLen = 0, res = 0;
    vector<int> len(n, 1), cnt(n, 1);
    for (int i = 0; i < n; ++i) {
        for (int j = 0; j < i; ++j) if (a[j] < a[i]) {
            if (len[j] + 1 > len[i]) { len[i] = len[j] + 1; cnt[i] = cnt[j]; }
            else if (len[j] + 1 == len[i]) cnt[i] += cnt[j];
        }
        if (len[i] > maxLen) { maxLen = len[i]; res = cnt[i]; }
        else if (len[i] == maxLen) res += cnt[i];
    }
    return res;
}
```

### 273. Perfect Squares · Medium
**Statement:** Fewest perfect squares summing to n.
**Key idea:** Unbounded coin-change DP with square "coins".
**Complexity:** Time O(n√n), Space O(n).
```cpp
int numSquares(int n) {
    vector<int> dp(n + 1, INT_MAX); dp[0] = 0;
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j * j <= i; ++j) dp[i] = min(dp[i], dp[i - j*j] + 1);
    return dp[n];
}
```

### 274. Longest Increasing Path in a Matrix · Hard
**Statement:** Longest strictly increasing path in a grid.
**Key idea:** DFS + memoization over cells.
**Complexity:** Time O(mn), Space O(mn).
```cpp
int longestIncreasingPath(vector<vector<int>>& m) {
    int R = m.size(), C = m[0].size(), best = 0;
    vector<vector<int>> memo(R, vector<int>(C, 0));
    function<int(int,int)> dfs = [&](int i, int j) -> int {
        if (memo[i][j]) return memo[i][j];
        int dx[]={0,0,1,-1}, dy[]={1,-1,0,0}, best2 = 1;
        for (int d = 0; d < 4; ++d) { int ni=i+dx[d], nj=j+dy[d];
            if (ni>=0&&nj>=0&&ni<R&&nj<C&&m[ni][nj]>m[i][j]) best2 = max(best2, 1 + dfs(ni, nj)); }
        return memo[i][j] = best2;
    };
    for (int i = 0; i < R; ++i) for (int j = 0; j < C; ++j) best = max(best, dfs(i, j));
    return best;
}
```

### 275. Burst Balloons · Hard
**Statement:** Max coins from bursting balloons (interval DP).
**Key idea:** DP on which balloon is burst last in each interval.
**Complexity:** Time O(n³), Space O(n²).
```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    vector<int> a(n + 2, 1);
    for (int i = 0; i < n; ++i) a[i+1] = nums[i];
    vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
    for (int len = 1; len <= n; ++len)
        for (int l = 1; l + len - 1 <= n; ++l) {
            int r = l + len - 1;
            for (int k = l; k <= r; ++k)
                dp[l][r] = max(dp[l][r], dp[l][k-1] + a[l-1]*a[k]*a[r+1] + dp[k+1][r]);
        }
    return dp[1][n];
}
```

### 276. Regular Expression Matching · Hard
**Statement:** Implement regex matching with '.' and '*'.
**Key idea:** 2D DP over pattern/text; '*' matches zero or more.
**Complexity:** Time O(mn), Space O(mn).
```cpp
bool isMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<vector<bool>> dp(m + 1, vector<bool>(n + 1, false));
    dp[0][0] = true;
    for (int j = 1; j <= n; ++j) if (p[j-1] == '*') dp[0][j] = dp[0][j-2];
    for (int i = 1; i <= m; ++i) for (int j = 1; j <= n; ++j) {
        if (p[j-1] == '*') {
            dp[i][j] = dp[i][j-2] || ((p[j-2] == '.' || p[j-2] == s[i-1]) && dp[i-1][j]);
        } else dp[i][j] = (p[j-1] == '.' || p[j-1] == s[i-1]) && dp[i-1][j-1];
    }
    return dp[m][n];
}
```

### 277. Distinct Subsequences · Hard
**Statement:** Count distinct subsequences of s equal to t.
**Key idea:** DP: match → dp[i-1][j-1]+dp[i-1][j], else dp[i-1][j].
**Complexity:** Time O(mn), Space O(n).
```cpp
int numDistinct(string s, string t) {
    int n = t.size();
    vector<unsigned long> dp(n + 1, 0); dp[0] = 1;
    for (char c : s)
        for (int j = n; j >= 1; --j) if (t[j-1] == c) dp[j] += dp[j-1];
    return dp[n];
}
```

### 278. Wildcard Matching · Hard
**Statement:** Pattern matching with '?' and '*'.
**Key idea:** DP where '*' matches any sequence; greedy also possible.
**Complexity:** Time O(mn), Space O(n).
```cpp
bool isWildcardMatch(string s, string p) {
    int m = s.size(), n = p.size();
    vector<bool> dp(n + 1, false); dp[0] = true;
    for (int j = 1; j <= n; ++j) dp[j] = dp[j-1] && p[j-1] == '*';
    for (int i = 1; i <= m; ++i) {
        bool prevDiag = dp[0]; dp[0] = false;
        for (int j = 1; j <= n; ++j) {
            bool tmp = dp[j];
            if (p[j-1] == '*') dp[j] = dp[j] || dp[j-1];
            else dp[j] = prevDiag && (p[j-1] == '?' || p[j-1] == s[i-1]);
            prevDiag = tmp;
        }
    }
    return dp[n];
}
```

---

## Group 14 — Bit Manipulation (12 problems: 279–290)

### 279. Single Number · Easy
**Statement:** Every element appears twice except one; find it.
**Key idea:** XOR cancels pairs, leaving the unique value.
**Complexity:** Time O(n), Space O(1).
```cpp
int singleNumber(vector<int>& a) {
    int x = 0; for (int v : a) x ^= v; return x;
}
```

### 280. Single Number II · Medium
**Statement:** Every element appears three times except one.
**Key idea:** Bitwise counters `ones`/`twos` tracking mod-3 counts.
**Complexity:** Time O(n), Space O(1).
```cpp
int singleNumberII(vector<int>& a) {
    int ones = 0, twos = 0;
    for (int x : a) { ones = (ones ^ x) & ~twos; twos = (twos ^ x) & ~ones; }
    return ones;
}
```

### 281. Number of 1 Bits (Hamming Weight) · Easy
**Statement:** Count set bits in an integer.
**Key idea:** `n &= n-1` clears the lowest set bit each iteration.
**Complexity:** Time O(#bits), Space O(1).
```cpp
int hammingWeight(uint32_t n) {
    int cnt = 0; while (n) { n &= n - 1; ++cnt; } return cnt;
}
```

### 282. Counting Bits · Easy
**Statement:** Count set bits for every number 0..n.
**Key idea:** `dp[i] = dp[i>>1] + (i&1)`.
**Complexity:** Time O(n), Space O(n).
```cpp
vector<int> countBits(int n) {
    vector<int> dp(n + 1, 0);
    for (int i = 1; i <= n; ++i) dp[i] = dp[i >> 1] + (i & 1);
    return dp;
}
```

### 283. Reverse Bits · Easy
**Statement:** Reverse the bits of a 32-bit integer.
**Key idea:** Shift result left, append the lowest input bit.
**Complexity:** Time O(32), Space O(1).
```cpp
uint32_t reverseBits(uint32_t n) {
    uint32_t res = 0;
    for (int i = 0; i < 32; ++i) { res = (res << 1) | (n & 1); n >>= 1; }
    return res;
}
```

### 284. Missing Number · Easy
**Statement:** Find the missing number in [0..n].
**Key idea:** XOR all indices and values, or sum difference.
**Complexity:** Time O(n), Space O(1).
```cpp
int missingNumber(vector<int>& a) {
    int x = a.size();
    for (int i = 0; i < (int)a.size(); ++i) x ^= i ^ a[i];
    return x;
}
```

### 285. Sum of Two Integers (no + operator) · Medium
**Statement:** Add two integers without using + or -.
**Key idea:** XOR is sum-without-carry; AND<<1 is the carry; loop.
**Complexity:** Time O(32), Space O(1).
```cpp
int getSum(int a, int b) {
    while (b) { unsigned carry = (unsigned)(a & b) << 1; a = a ^ b; b = carry; }
    return a;
}
```

### 286. Power of Two · Easy
**Statement:** Check if a number is a power of two.
**Key idea:** Exactly one set bit: `n > 0 && (n & (n-1)) == 0`.
**Complexity:** Time O(1), Space O(1).
```cpp
bool isPowerOfTwo(int n) { return n > 0 && (n & (n - 1)) == 0; }
```

### 287. Bitwise AND of Numbers Range · Medium
**Statement:** AND of all numbers in [left, right].
**Key idea:** Common prefix of left and right (shift until equal).
**Complexity:** Time O(log n), Space O(1).
```cpp
int rangeBitwiseAnd(int left, int right) {
    int shift = 0;
    while (left < right) { left >>= 1; right >>= 1; ++shift; }
    return left << shift;
}
```

### 288. Subsets via Bitmask · Medium
**Statement:** Generate all subsets using bit enumeration.
**Key idea:** Each of 2ⁿ masks selects a subset.
**Complexity:** Time O(n·2ⁿ), Space O(1).
```cpp
vector<vector<int>> subsetsBitmask(vector<int>& a) {
    int n = a.size(); vector<vector<int>> res;
    for (int mask = 0; mask < (1 << n); ++mask) {
        vector<int> cur;
        for (int i = 0; i < n; ++i) if (mask & (1 << i)) cur.push_back(a[i]);
        res.push_back(move(cur));
    }
    return res;
}
```

### 289. Maximum XOR of Two Numbers · Medium
**Statement:** Maximum XOR of any two numbers in the array.
**Key idea:** Greedy bit-by-bit using a prefix hash set (or trie).
**Complexity:** Time O(32n), Space O(n).
```cpp
int findMaximumXOR(vector<int>& a) {
    int maxXor = 0, mask = 0;
    for (int i = 31; i >= 0; --i) {
        mask |= (1 << i);
        unordered_set<int> prefixes;
        for (int x : a) prefixes.insert(x & mask);
        int cand = maxXor | (1 << i);
        for (int p : prefixes) if (prefixes.count(cand ^ p)) { maxXor = cand; break; }
    }
    return maxXor;
}
```

### 290. Divide Two Integers (no division) · Medium
**Statement:** Divide without *, /, or %.
**Key idea:** Subtract shifted divisors (doubling) — bit-shift long division.
**Complexity:** Time O(log²n), Space O(1).
```cpp
int divide(int dividend, int divisor) {
    if (dividend == INT_MIN && divisor == -1) return INT_MAX;
    long a = labs(dividend), b = labs(divisor), res = 0;
    while (a >= b) { long temp = b, m = 1;
        while (a >= (temp << 1)) { temp <<= 1; m <<= 1; }
        a -= temp; res += m; }
    return ((dividend < 0) ^ (divisor < 0)) ? -res : res;
}
```

---

## Group 15 — Design (10 problems: 291–300)

### 291. LRU Cache · Medium
**Statement:** O(1) get/put least-recently-used cache. (See #60.)
**Key idea:** Hash map + doubly linked list (`std::list`).
**Complexity:** Time O(1) per op, Space O(capacity).
```cpp
// See problem 60.
```

### 292. LFU Cache · Hard
**Statement:** O(1) least-frequently-used cache (ties broken by recency).
**Key idea:** Map key→(value,freq,iterator) + freq→list of keys + minFreq.
**Complexity:** Time O(1) per op, Space O(capacity).
```cpp
class LFUCache {
    int cap, minFreq = 0;
    unordered_map<int, pair<int,int>> kv;                 // key -> {val, freq}
    unordered_map<int, list<int>> freqList;               // freq -> keys (LRU order)
    unordered_map<int, list<int>::iterator> pos;          // key -> iterator
    void touch(int key) {
        int f = kv[key].second;
        freqList[f].erase(pos[key]);
        if (freqList[f].empty() && f == minFreq) ++minFreq;
        kv[key].second = ++f;
        freqList[f].push_front(key); pos[key] = freqList[f].begin();
    }
public:
    LFUCache(int c): cap(c) {}
    int get(int key) { if (!kv.count(key)) return -1; touch(key); return kv[key].first; }
    void put(int key, int val) {
        if (cap == 0) return;
        if (kv.count(key)) { kv[key].first = val; touch(key); return; }
        if ((int)kv.size() == cap) {
            int evict = freqList[minFreq].back(); freqList[minFreq].pop_back();
            kv.erase(evict); pos.erase(evict);
        }
        kv[key] = {val, 1}; freqList[1].push_front(key); pos[key] = freqList[1].begin(); minFreq = 1;
    }
};
```

### 293. Trie (Prefix Tree) · Medium
**Statement:** Implement insert/search/startsWith.
**Key idea:** 26-way children nodes with end-of-word flags.
**Complexity:** Time O(L) per op, Space O(total chars).
```cpp
class Trie {
    struct Node { Node* c[26] = {}; bool end = false; };
    Node* root = new Node();
public:
    void insert(string w) { Node* n = root;
        for (char ch : w) { int i = ch-'a'; if (!n->c[i]) n->c[i] = new Node(); n = n->c[i]; }
        n->end = true; }
    bool find(string w, bool prefix) { Node* n = root;
        for (char ch : w) { int i = ch-'a'; if (!n->c[i]) return false; n = n->c[i]; }
        return prefix || n->end; }
    bool search(string w) { return find(w, false); }
    bool startsWith(string p) { return find(p, true); }
};
```

### 294. Add and Search Word (wildcard) · Medium
**Statement:** Support search with '.' matching any character.
**Key idea:** Trie with DFS branching on '.'.
**Complexity:** Time O(26^dots · L), Space O(total chars).
```cpp
class WordDictionary {
    struct Node { Node* c[26] = {}; bool end = false; };
    Node* root = new Node();
public:
    void addWord(string w) { Node* n = root;
        for (char ch : w) { int i = ch-'a'; if (!n->c[i]) n->c[i] = new Node(); n = n->c[i]; }
        n->end = true; }
    bool search(string w) {
        function<bool(Node*,int)> dfs = [&](Node* n, int k) -> bool {
            if (k == (int)w.size()) return n->end;
            if (w[k] == '.') { for (auto* nx : n->c) if (nx && dfs(nx, k+1)) return true; return false; }
            int i = w[k]-'a'; return n->c[i] && dfs(n->c[i], k+1);
        };
        return dfs(root, 0);
    }
};
```

### 295. Min Stack · Medium
**Statement:** Stack with O(1) getMin. (See #62.)
**Key idea:** Store paired running minimum.
**Complexity:** Time O(1) per op, Space O(n).
```cpp
// See problem 62.
```

### 296. Implement Queue using Stacks · Easy
**Statement:** FIFO from two stacks. (See #67.)
**Key idea:** Lazy transfer between in/out stacks.
**Complexity:** Amortized O(1), Space O(n).
```cpp
// See problem 67.
```

### 297. Design Twitter · Medium
**Statement:** postTweet, getNewsFeed (10 most recent), follow, unfollow.
**Key idea:** Per-user tweet lists with timestamps; merge followees via a heap.
**Complexity:** getFeed O(N log k), Space O(N).
```cpp
class Twitter {
    int time = 0;
    unordered_map<int, vector<pair<int,int>>> tweets;   // user -> {time, id}
    unordered_map<int, unordered_set<int>> follows;
public:
    void postTweet(int u, int id) { tweets[u].push_back({time++, id}); }
    void follow(int a, int b) { if (a != b) follows[a].insert(b); }
    void unfollow(int a, int b) { follows[a].erase(b); }
    vector<int> getNewsFeed(int u) {
        priority_queue<pair<int,int>> pq;
        auto add = [&](int user){ for (auto& t : tweets[user]) pq.push(t); };
        add(u); for (int f : follows[u]) add(f);
        vector<int> res;
        while (!pq.empty() && (int)res.size() < 10) { res.push_back(pq.top().second); pq.pop(); }
        return res;
    }
};
```

### 298. Serialize and Deserialize BST · Medium
**Statement:** Encode/decode a BST compactly. (See #95 for general trees.)
**Key idea:** Preorder; on decode, use value bounds to rebuild (no null markers).
**Complexity:** Time O(n), Space O(n).
```cpp
string serializeBST(TreeNode* r) {
    string s; function<void(TreeNode*)> pre = [&](TreeNode* n){ if (!n) return;
        s += to_string(n->val) + " "; pre(n->left); pre(n->right); }; pre(r); return s;
}
TreeNode* deserializeBST(string data) {
    stringstream ss(data); vector<int> v; int x; while (ss >> x) v.push_back(x);
    int idx = 0;
    function<TreeNode*(long,long)> build = [&](long lo, long hi) -> TreeNode* {
        if (idx == (int)v.size() || v[idx] < lo || v[idx] > hi) return nullptr;
        int val = v[idx++]; TreeNode* n = new TreeNode(val);
        n->left = build(lo, val); n->right = build(val, hi); return n;
    };
    return build(LONG_MIN, LONG_MAX);
}
```

### 299. Design Hit Counter · Medium
**Statement:** Count hits in the past 5 minutes (300 s).
**Key idea:** Circular buffers of 300 slots keyed by second.
**Complexity:** Time O(1) amortized, Space O(300).
```cpp
class HitCounter {
    vector<int> times, hits;
public:
    HitCounter(): times(300, 0), hits(300, 0) {}
    void hit(int ts) { int i = ts % 300;
        if (times[i] != ts) { times[i] = ts; hits[i] = 1; } else ++hits[i]; }
    int getHits(int ts) { int total = 0;
        for (int i = 0; i < 300; ++i) if (ts - times[i] < 300) total += hits[i];
        return total; }
};
```

### 300. Insert Delete GetRandom O(1) · Medium
**Statement:** Support insert/remove/getRandom in O(1). (See #164.)
**Key idea:** Vector + index map with swap-remove.
**Complexity:** Time O(1) avg, Space O(n).
```cpp
// See problem 164.
```

---

*End of Appendix B — 300 problems across 15 groups.*









