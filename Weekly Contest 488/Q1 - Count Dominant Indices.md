# [Count Dominant Indices](https://leetcode.com/problems/count-dominant-indices/description/)

## Question
You are given an integer array nums of length n.

An element at index i is called dominant if: nums\[i\] > average(nums\[i + 1\], nums\[i + 2\], ..., nums\[n - 1\])

Your task is to count the number of indices i that are dominant.

The average of a set of numbers is the value obtained by adding all the numbers together and dividing the sum by the total number of numbers.

Note: The rightmost element of any array is not dominant.

## Explanation
Pretty Easy, just maintain a running average and iterate from the end to the start while counting the number of dominant elements.

## Code
```cpp
class Solution {
public:
    int dominantIndices(vector<int>& nums) {
        if(nums.size() <= 1) return 0;
        int n = nums.size();
        double currAvg = nums[n-1];
        int domIdxCt = 0;

        for(int i = n-2; i >= 0; i--){
            if((double)nums[i] > currAvg) domIdxCt++;

            int numElements = n-i-1;

            currAvg = ((numElements * currAvg) + nums[i]) / (numElements + 1);
        }

        return domIdxCt;
    }
};
```
