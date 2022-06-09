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
## 242. Valid Anagram
``` javascript
const isAnagram = function(s, t) {
    if (s.length !== t.length) return false;

    let mapS = {};
    let mapT = {};

    for (let i = 0; i < s.length; i++) {
        if (!mapS[s[i]]) {
            mapS[s[i]] = 1;
        } else {
            mapS[s[i]] = mapS[s[i]] + 1;
        }

    }

    for (let j = 0; j < t.length; j++) {
        if (!mapT[t[j]]) {
            mapT[t[j]] = 1;
        } else {
            mapT[t[j]] = mapT[t[j]] + 1;
        }
    }

    for (let char in mapS) {
        if (mapS[char] !== mapT[char]) {
            return false;
        }
    }
    return true;
}
console.log(isAnagram("ab", "a")); // false
console.log(isAnagram("anagram", "nagaram")); // true
// Time O(s+t), space O(s+t)
```
## 1. Two sum
``` javascript
function twoSum(nums, target) {
    for (let i = 0; i < nums.length; i++) {
        for (let j = i + 1; j < nums.length; j++) {
            if (nums[i] + nums[j] === target) {
                return [i, j];
            }
        }
    }

    return undefined;
};
console.log(twoSum([2, 7, 11, 15], 9));
console.log(twoSum([3, 2, 4], 6));
// Time O(n*n), space O(1)
//////////////////////////
/////////////////////////
function twoSum(nums, target) {
    let map = {};

    for (let i = 0; i < nums.length; i++) {
        map[nums[i]] = i;
    }

    for (let j = 0; j < nums.length; j++) {
        let complement = target - nums[j];

        if (map[complement] !== undefined && map[complement] !== j) {
            return [j, map[complement]];
        }
    }

    return undefined;
};
console.log(twoSum([2, 7, 11, 15], 9));
console.log(twoSum([3, 2, 4], 6));
// Time O(n), space O(n)
```
## 49. Group Anagrams
``` javascript
const groupAnagrams = function(strs) {
    const sortedStrs = strs.map(word => word.split('').sort().join(''));
    //['aet', 'aet', 'ant', 'aet', 'ant', 'abt']
    const map = {};

    for (let i = 0; i < strs.length; i++) {
        console.log([sortedStrs[i]])
        if (!map[sortedStrs[i]]) {
            map[sortedStrs[i]] = [strs[i]];
        } else {
            map[sortedStrs[i]].push(strs[i]);
        }
    }

    return Object.values(map);
};

console.log(groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"]));
// Time O(n*nlogn), Space O(n)
```
## 347. Top K Frequent Elements
``` javascript
const topKFrequent = function(nums, k) {
    let map = new Map();

    for (let value of nums) {
        if (!map.has(value)) {
            map.set(value, 1);
        } else {
            map.set(value, map.get(value) + 1);
        }
    }
    console.log(map); // {4 => 3, 2 => 2, 3 => 1}

    let arrayOfPairs = [];

    for (let [key, value] of map) {
        arrayOfPairs.push([key, value]); [[4, 3], [2, 2], [3, 1]]
    }

    arrayOfPairs.sort((a, b) => b[1] - a[1]); // values are now sorted

    let result = [];

    for (let i = 0; i < k; i++) {
        result.push(arrayOfPairs[i][0]);
    }

    return result;
};
console.log(topKFrequent([4, 4, 4, 2, 2, 3], 2)); // [4, 2]
```
## 238. Product of Array Except Self
``` javascript
const productExceptSelf = function(nums) {
    const output = [];
    const size = nums.length;
    debugger;
    // calculate product from the left side
    for (let i = 0, acc = 1; i < size; i++) {
        output[i] = acc;
        acc *= nums[i];
    }
    // calculate product from the right side
    for (let i = size - 1, acc = 1; i >= 0; i--) {
        output[i] *= acc;
        acc *= nums[i];
    }

    return output;
};
console.log(productExceptSelf([1, 2, 3, 4])); // [24,12,8,6]
// Time O(n), Space O(n)
```