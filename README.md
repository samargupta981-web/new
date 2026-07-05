# Leetcode
<br>
Author- Samar Gupta
<br>
problem 78
<br>
class Solution {
public:
    vector<vector<int>> ans;
    vector<int> subset;

    void backtrack(vector<int>& nums, int index) {
        // Base case
        if (index == nums.size()) {
            ans.push_back(subset);
            return;
        }

        // Include current element
        subset.push_back(nums[index]);
        backtrack(nums, index + 1);

        // Backtrack
        subset.pop_back();

        // Exclude current element
        backtrack(nums, index + 1);
    }

    vector<vector<int>> subsets(vector<int>& nums) {
        backtrack(nums, 0);
        return ans;
    }
};
