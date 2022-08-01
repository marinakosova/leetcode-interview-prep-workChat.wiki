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
//////////////////////
/////////////////////
function twoSum(nums, target) {
    let left = 0;
    let right = nums.length - 1;

    while (left < right) {
        if (nums[left] + nums[right] === target) {
            return [left, right];
        }


        if (nums[left] + nums[right] > target) {
            right--;
        } else {
            left++;
        }
    }
}
console.log(twoSum([2, 7, 11, 15], 13)); // [0, 2]
// Time O(n), space O(1)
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
## 6. 3Sum
``` javascript
//Given an array nums of n integers, are there elements a, b, c in nums such that a + b + c = 0?
//Find all unique triplets in the array which gives the sum of zero.

const array = [-1, 0, 1, 2, -1, -4];

const threeSum = function (nums, target = 0) {
  const result = [];

  // we need 3 values for this to work
  // so return an empty array if we have less than 3
  if (nums.length < 3) {
    return result;
  }

  // sorting is ok because the function is already O(n^2)
  // and sort is O(nlogn)
  // this also lets us stop iterating once weve passed the target value
  nums = nums.sort((a, b) => a - b);

  // well use i as our anchor as we move through the array
  // we stop at nums.length - 2 to prevent undefined for k
  for (let i = 0; i < nums.length - 2; i++) {
    // because we sorted the array already
    // we can stop here if the current iterator is greater than the target value
    if (nums[i] > target) {
      break;
    }

    // if our iterator is the same as the previous value
    // skip it to prevent duplicate results
    if (i > 0 && nums[i] === nums[i - 1]) {
      continue;
    }

    // start j at i + 1
    let j = i + 1;

    // start k at end of array
    let k = nums.length - 1;

    // walking j and k towards each other to find all possible values
    // with i as our anchor value
    while (j < k) {
      let sum = nums[i] + nums[j] + nums[k];
      if (sum === target) {
        result.push([nums[i], nums[j], nums[k]]);

        // skip duplicate values of j and k
        while (nums[j] === nums[j + 1]) j++;
        while (nums[k] === nums[k - 1]) k--;

        // move j and k inward
        j++;
        k--;
        continue;
      }
      if (sum < target) {
        j++;
        continue;
      }
      if (sum > target) {
        k--;
        continue;
      }
    }
  }
  return result;
};

console.log(threeSum(array)); // [[-1,-1,2],[-1,0,1]]
```
## 125. Valid Palindrome
``` javascript
const isPalindrome = function(s) {
    s = s.replace(/[\W|_]/g, '').toLowerCase();
    let left = 0,
        right = s.length - 1;

    while (left < right) {
        if (s[left] !== s[right]) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```
## 26. Remove Duplicates from Sorted Array
``` javascript
// Given an array of sorted numbers, remove all duplicates from it. 
// You should not use any extra space; after removing the duplicates in-place 
// return the length of the subarray that has no duplicate in it.

// Input: [2, 3, 3, 3, 6, 9, 9]
// Output: 4
// Explanation: The first four elements after removing the duplicates will be [2, 3, 6, 9].

// Input: [2, 2, 2, 11]
// Output: 2
// Explanation: The first two elements after removing the duplicates will be [2, 11].
const removeDuplicates = function(nums) {
    let nextNonDuplicate = 1;

    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== nums[nextNonDuplicate - 1]) {
            nums[nextNonDuplicate] = nums[i];
            nextNonDuplicate++;
        }
    }
    return nextNonDuplicate;
};
console.log(removeDuplicates([2, 2, 2, 11]));
```
## 977. Squares of a Sorted Array
``` javascript
// Given a sorted array, create a new array containing squares of all the numbers 
// of the input array in the sorted order.

// Input: [-2, -1, 0, 2, 3]
// Output: [0, 1, 4, 4, 9]

// Input: [-3, -1, 0, 1, 2]
// Output: [0, 1, 1, 4, 9]
const sortedSquares = function(nums) {
    let resultArray = [];

    for (let i = 0; i < nums.length; i++) {
        let squaresNum = nums[i] * nums[i];
        resultArray.push(squaresNum);
    }

    return resultArray.sort((a, b) => a - b);
};
console.log(sortedSquares([-7, -3, 2, 3, 11])); // [4, 9, 9, 49, 121]
// Space O(n), Time O(nlogn)

////////////////////
///////////////////
const sortedSquares2 = function(nums) {
    let resultArray = [];
    let left = 0;
    let right = nums.length - 1;
    let index = nums.length - 1;

    while (left <= right) {
        if (Math.abs(nums[right] > Math.abs(nums[left]))) {
            resultArray[index] = nums[right] * nums[right];
            right--;
        } else {
            resultArray[index] = nums[left] * nums[left];
            left++;
        }
        index--;
    }
    return resultArray;
}
// Space O(n), Time O(n)
```
## 1480. Running Sum of 1d Array
``` javascript
// Given an array nums. We define a running sum of an array as runningSum[i] = sum(nums[0]…nums[i]).
// Return the running sum of nums.
// Input: nums = [1,2,3,4]
// Output: [1,3,6,10]
// Explanation: Running sum is obtained as follows: [1, 1+2, 1+2+3, 1+2+3+4].

const runningSum = function(nums) {
    // solution with
    //  const resultArray = [nums[0]];
    
    //  for(let i = 1; i < nums.length; i++) {
    //      resultArray[i] = nums[i] + resultArray[i - 1];
    //  }
    //  return resultArray;
    
    // solution without extra memory
    for(let i = 1; i < nums.length; i++) {
        nums[i] = nums[i] + nums[i - 1];
    }
    return nums;
};
```
## 1672. Richest Customer Wealth
``` javascript
// You are given an m x n integer grid accounts where accounts[i][j] is the amount of money 
// the i​​​​​​​​​​​th​​​​ customer has in the j​​​​​​​​​​​th​​​​ bank. Return the wealth that the richest customer has.
// Input: accounts = [[1,2,3],[3,2,1]]
// Output: 6
// Explanation:
// 1st customer has wealth = 1 + 2 + 3 = 6
// 2nd customer has wealth = 3 + 2 + 1 = 6
// Both customers are considered the richest with a wealth of 6 each, so return 6.

const maximumWealth = function(accounts) {
    let maxWealth = 0;
    let sum = 0;
    
    for(let i = 0; i < accounts.length; i++) {
        sum = 0;
        for(let j = 0; j < accounts[i].length; j++) {
            sum += accounts[i][j];
        }
        if(sum > maxWealth) {
            maxWealth = sum;
        }
    }
    return maxWealth;
};
```