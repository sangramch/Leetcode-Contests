# [Maximum Score Using Exactly K Pairs](https://leetcode.com/problems/maximum-score-using-exactly-k-pairs/)

## Question
You are given two integer arrays `nums1` and `nums2` of lengths `n` and `m` respectively, and an integer `k`.

You must choose **exactly** `k` pairs of indices `(i1, j1), (i2, j2), ..., (ik, jk)` such that:

* `0 <= i1 < i2 < ... < ik < n`
* `0 <= j1 < j2 < ... < jk < m`

For each chosen pair `(i, j)`, you gain a score of `nums1[i] * nums2[j]`.

The total **score** is the **sum** of the products of all selected pairs.

Return an integer representing the **maximum** achievable total score.

* `1 <= n == nums1.length <= 100`
* `1 <= m == nums2.length <= 100`
* `-106 <= nums1[i], nums2[i] <= 106`
* `1 <= k <= min(n, m)`

## Explanation
This is a classic DP on subsequences problem where the pick/notpick pattern is used. We explore 3 possibilities in every iteration: 
1. pick the current i and j
2. don't pick the current i but keep the j
3. don't pick the current j and pick the i

We don't use a possibility of not picking both i and j as that branch is mathematically covered by the second two.

When k is 0, we know that no more pairs can be formed, so we can return the max sum as zero.
When i or j exceeds the size of the arrays, we return a large negative value to denote an invalid value. This will never be considered as max.
We don't return 0 as the max sum can be negative and this can affect later calculations.

## Code
### Recursive Method - TLE \: TC - O(3^(m+n)) SC - O(max(m, n))
```cpp
class Solution {
public:
    long long INF = LLONG_MAX/2;
    long long scoreHelper(vector<int>& nums1, vector<int>& nums2, int i, int j, int k){
        if(k == 0) return 0;
        if(i == nums1.size() || j == nums2.size()) return -INF;

        long long ans = -INF;
        ans = max(ans, scoreHelper(nums1, nums2, i+1, j, k));
        ans = max(ans, scoreHelper(nums1, nums2, i, j+1, k));
        ans = max(ans, scoreHelper(nums1, nums2, i+1, j+1, k-1) + ((long long)nums1[i] * nums2[j]));

        return ans;
    }
    long long maxScore(vector<int>& nums1, vector<int>& nums2, int k) {
        return scoreHelper(nums1, nums2, 0, 0, k);
    }
};
```
### Memoization - TLE : TC - O(m\*n\*k) SC - O(m\*n\*k + max(m,n))
```cpp
class Solution {
public:
    long long INF = LLONG_MAX/2;
    long long scoreHelper(vector<int>& nums1, vector<int>& nums2, int i, int j, int k, vector<vector<vector<long long>>>& dp){
        if(k == 0) return 0;
        if(i == nums1.size() || j == nums2.size()) return -INF;

        if(dp[i][j][k] != -INF) return dp[i][j][k];

        long long ans = -INF;
        ans = max(ans, scoreHelper(nums1, nums2, i+1, j, k, dp));
        ans = max(ans, scoreHelper(nums1, nums2, i, j+1, k, dp));
        ans = max(ans, scoreHelper(nums1, nums2, i+1, j+1, k-1, dp) + ((long long)nums1[i] * nums2[j]));

        return dp[i][j][k] = ans;
    }

    long long maxScore(vector<int>& nums1, vector<int>& nums2, int k) {
        vector<vector<vector<long long>>> dp(nums1.size(), vector<vector<long long>>(nums2.size(), vector<long long>(k+1, -INF)));
        return scoreHelper(nums1, nums2, 0, 0, k, dp);
    }
};
```
### Tabulization \: TC - O(m\*n\*k) SC - O(m\*n\*k)
```cpp
class Solution {
public:
    long long INF = LLONG_MAX/2;
    long long maxScore(vector<int>& nums1, vector<int>& nums2, int k) {
        int m = nums1.size(), n = nums2.size();
        vector<vector<vector<long long>>> dp(m + 1, vector<vector<long long>>(n + 1, vector<long long>(k+1, -INF)));

        for(int i = 0; i <= m; i++){
            for(int j = 0; j <= n; j++){
                dp[i][j][0] = 0;
            }
        }

        for(int i = m-1; i >= 0; i--){
            for(int j = n-1; j >= 0; j--){
                for(int l = 1; l <=k; l++){
                    long long ans = -INF;
                    ans = max(ans, dp[i+1][j][l]);
                    ans = max(ans, dp[i][j+1][l]);
                    ans = max(ans, dp[i+1][j+1][l-1] + ((long long)nums1[i] * nums2[j]));

                    dp[i][j][l] = ans;
                }
            }
        }
        return dp[0][0][k];
    }
};
```
### Space Optimization \: TC - O(m * n * k) SC - O(m*n)
```cpp
class Solution {
public:
    long long INF = LLONG_MAX/2;
    long long maxScore(vector<int>& nums1, vector<int>& nums2, int k) {
        int m = nums1.size(), n = nums2.size();
        vector<vector<long long>> prev(m+1, vector<long long>(n+1, 0));

        for(int l = 1; l <=k; l++){
            vector<vector<long long>> curr(m+1, vector<long long>(n+1, -INF));
            for(int i = m-1; i >= 0; i--){
                for(int j = n-1; j >= 0; j--){
                    long long ans = -INF;
                    ans = max(ans, curr[i+1][j]);
                    ans = max(ans, curr[i][j+1]);
                    ans = max(ans, prev[i+1][j+1] + ((long long)nums1[i] * nums2[j]));

                    curr[i][j] = ans;
                }
            }
            prev = curr;
        }
        return prev[0][0];
    }
};
```