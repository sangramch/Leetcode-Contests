# [Count Subarrays With Cost Less Than or Equal to K](https://leetcode.com/problems/count-subarrays-with-cost-less-than-or-equal-to-k/description/)

## Question
You are given an integer array `nums`, and an integer `k`.

For any subarray `nums[l..r]`, define its **cost** as:

`cost = (max(nums[l..r]) - min(nums[l..r])) * (r - l + 1)`.

Return an integer denoting the number of subarrays of `nums` whose cost is **less than or equal** to `k`.

**Constraints:**

* `1 <= nums.length <= 105`
* `1 <= nums[i] <= 109`
* `0 <= k <= 1015`

## Explanation
#### Sliding Window
The problem asks for the number of valid subarrays. Since all numbers are positive, the "Cost" function has a **monotonic property**:
* Expanding a subarray (increasing `j`) generally **increases** the cost (length increases, max-min difference likely increases).
* Shrinking a subarray (increasing `i`) generally **decreases** the cost.
This suggests a **Sliding Window** approach. We iterate `j` (right bound) from $0$ to $N$. For every `j`, we find the smallest `i` (left bound) such that the window `nums[i...j]` satisfies the condition `cost <= k`.

#### Efficient Min/Max
A standard sliding window takes $O(N)$. However, calculating the cost requires finding the `min` and `max` of the current window.
* A naive scan takes $O(K)$ per step, leading to $O(N^2)$ total.
* We need a way to query the min/max in $O(1)$ time.
**Solution:** Use **Two Monotonic Deques**.
* **Max Deque (`maxIdx`):** Stores indices of elements in decreasing order. The front is always the index of the maximum element in the current window.
* **Min Deque (`minIdx`):** Stores indices of elements in increasing order. The front is always the index of the minimum element.

#### Algorithm
We iterate `j` from $0$ to $nums.length$:
1. **Update Deques (Maintain Monotonicity):**
   * Before adding `nums[j]`, remove indices from the _back_ of `maxIdx` if their values are $\le nums[j]$ (they can never be the max again).
   * Similarly, remove indices from the _back_ of `minIdx` if their values are $\ge nums[j]$.
   * Add `j` to both deques.
2. **Shrink Window (Validate Cost):**
   * Check the current cost: `(nums[maxIdx.front()] - nums[minIdx.front()]) * (j - i + 1)`.
   * While the cost $> k$, we must shrink the window from the left (`i++`).
   * **Crucial Step:** As we increment `i`, if `maxIdx.front()` or `minIdx.front()` equals the old `i`, pop them from the _front_ (they are leaving the window).
3. **Count Subarrays:**
   * Once the while loop ends, the window `[i, j]` is valid.
   * Since `[i, j]` is valid, **all** smaller subarrays ending at `j` (e.g., `[i+1, j]`, `[i+2, j]`) are also valid.
   * There are exactly `j - i + 1` such subarrays. Add this to the answer.
### Summary
By using monotonic deques, we reduce the min/max lookup to $O(1)$. By using the sliding window, we process each element at most twice (once added to `j`, once removed by `i`).
**Total Time Complexity:** $O(N)$.
**Total Space Complexity:** $O(N)$.

## Code
```cpp
class Solution {
public:
    long long countSubarrays(vector<int>& nums, long long k) {
        deque<int> maxIdx, minIdx;
        int i = 0, j = 0;

        long long ans = 0;

        while(j < nums.size()){
            while(!maxIdx.empty() && nums[maxIdx.back()] <= nums[j]){
                maxIdx.pop_back();
            }
            maxIdx.push_back(j);

            while(!minIdx.empty() && nums[minIdx.back()] >= nums[j]){
                minIdx.pop_back();
            }
            minIdx.push_back(j);

            int max = nums[maxIdx.front()];
            int min = nums[minIdx.front()];

            while( (long long)(max - min) * (j - i + 1) > k){
                if(maxIdx.front() == i) maxIdx.pop_front();
                if(minIdx.front() == i) minIdx.pop_front();
                i++;

                max = nums[maxIdx.front()];
                min = nums[minIdx.front()];
            }

            ans += j - i + 1;
            j++;
        }

        return ans;
    }
};
```