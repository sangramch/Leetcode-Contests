# [Merge Adjacent Equal Elements](https://leetcode.com/problems/merge-adjacent-equal-elements/description/)

## Question
You are given an integer array `nums`.

You must **repeatedly** apply the following merge operation until no more changes can be made:

* If any **two adjacent elements are equal**, choose the **leftmost** such adjacent pair in the current array and replace them with a single element equal to their **sum**.

After each merge operation, the array size **decreases** by 1. Repeat the process on the updated array until no more changes can be made.

Return the final array after all possible merge operations.

## Explanation
This is done using a stack. When iterating from the start to end of the array, first check if the top of the stack is equal to the current element. If it is not equal then simply insert it. If it is equal then pop the top element and insert (2 * current element). However, we cannot directly insert it as we need to check further elements if they are equal to this new one. So instead of pushing, make this new element the current element and try again. Do this until the top number is not equal. Then insert the current element.

## Code
```cpp
class Solution {
public:
    vector<long long> mergeAdjacent(vector<int>& nums) {
        vector<long long> retVal;

        for(int i = 0; i < nums.size() ; i++){
            long long currVal = nums[i];
            
            while(!retVal.empty() && retVal.back() == currVal){
                retVal.pop_back();
                currVal = currVal*2;
            }

            retVal.push_back(currVal);
        }

        return retVal;
    }
};
```
