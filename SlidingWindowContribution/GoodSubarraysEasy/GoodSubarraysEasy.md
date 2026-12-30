# Good Subarrays Easy [Facebook, Google, Amazon, Microsoft]

```
Problem Description

Given an array of integers A, a subarray of an array is said to be good if it fulfills any one of the criteria:
1. Length of the subarray is be even, and the sum of all the elements of the subarray must be less than B.
2. Length of the subarray is be odd, and the sum of all the elements of the subarray must be greater than B.
Your task is to find the count of good subarrays in A.

Problem Constraints

1 <= len(A) <= 5 x 10^3
1 <= A[i] <= 10^3
1 <= B <= 10^7

Input:
A = [1, 2, 3, 4, 5]
B = 4

Ouput=
6
```
## My brute force approach.
- We will initiate n = len(A).
- Now we will initiate a variable good_array = 0.
- We will run a for loop for i in range(n), which has a time complexity of O(n).
- We'll create one more nested for loop, which is for j in range(i+1, n+1), which has a time complexity of O(n).
- We will find the subarray, which is sub_array = A[i:j]
- We'll initiate a variable sum_sub_array is equal to sum(sub_array), so that we can find the sum of the given subarray.
- It's time to find the good subarrays. If the length of the subarray is divisible by 2, which gives remainder 0, and the subarray sum is less than given capital B, then we will increase the good array sum by 1.
- Else if the length of the subarray is divisible by 2 and which gives a remainder not 0 and subarray sum is greater than the given b, then we will consider that is a good subarray and we will increase the good_subarray by 1.
- And finally, at the end, outside of all the for loops, we will return the good array's count.

## My optimized approach.
- Same way, we'll initiate n = len(A) and initiate good_arrays equal to 0.
- We'll create a for loop in that for i in range(n). Inside the loop, create a subarray_sum equal to 0.
- Inside that, one more for loop which for j in range of (i + 1, n + 1). Here the magic part is we don't need to again and again find the subarray, and again we don't need to do the sum, which costs us order of time complexity O(n), and which we need to reduce.
- Now this I am reducing by initiating subarray_sum += A[j - 1]. So that I am not calculating, finding the subarray again, and I am not calculating again. So this repetitive process I am decreasing, so that it makes the time complexity O(1).
- It's time to find the good subarrays. So as per the definition from the question, if the subarray length is divisible by 2, so that remainder is equal to 0 and subarray sum is less than the given b, then you add good_array by 1.
- And one more condition is that else if the length of the given subarray is divisible by 2, so that we will not get a remainder 0, which makes odd length of the subarray, and subarray_sum is greater than given b.
- Now we found the good arrays count. Now, out of the two for loops, we will return the good arrays, which concludes our problem here.














