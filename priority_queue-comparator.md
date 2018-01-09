https://leetcode.com/problems/find-k-pairs-with-smallest-sums/discuss/84607
```cpp
auto comp = [&nums1, &nums2](pair<int, int> a, pair<int, int> b) {
            return nums1[a.first] + nums2[a.second] > nums1[b.first] + nums2[b.second];};
```