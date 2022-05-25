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

    for (char in mapS) {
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