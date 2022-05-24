[List of Leetcode problems](https://neetcode.io/)

## 217. Contains Duplicate
``` javascript
const containsDuplicate = function(nums) {
    let map = {};

    for (let i = 0; i < nums.length; i++) {
        if (!map[nums[i]]) {
            map[nums[i]] = 1;
        } else {
            map[nums[i]] = map[nums[i]] + 1;
            return true;
        }
    }

    return false;
};
// Time O(n), space O(n)
```