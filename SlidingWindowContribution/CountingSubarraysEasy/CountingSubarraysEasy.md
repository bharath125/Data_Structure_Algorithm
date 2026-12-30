#  Counting Subarrays Easy [Facebook, Google, Amazon, Microsoft]

```
Problem Description

Given an array A of N non-negative numbers and a non-negative number B,
you need to find the number of subarrays in A with a sum less than B.
We may assume that there is no overflow.

Input:
 A = [2, 5, 6]
 B = 10

 Ouput:
 4

```

## Brute force approach.
- First, initiate a variable n where n = len(A).
- Next, we will initiate a variable count_sub_array = 0.
- Now we will run a for loop, which is `for i in range(n)`, which has a time complexity of O(N).
- Now we'll create one more for loop for j in range(i+1, n+1). Why i + 1? We are starting in the second element, we need to compare with from the i + 1th index of the element. TC : O(N)
- Now inside this for loop, we will initiate one more variable, which is sub_array =  [i:j]. which has time complexity of O(N)
- Now we will calculate the sum here, which is we will initiate a variable with sum_sub_array = sum(sub_array). which has time complexity of O(N).
- Now we will check if the sum_sub_array is less than the given value of B.
- If the sum_sub_array is less than given capital B value, then we will increase the count by 1 by updating the count_sub_array += 1, which is Python notation.
- Now at the final, outside of the for i in range(n) loop, we will return the count_sub_array, which is our value we need.

## Optimized approach.
- From the brute force solution, we need to reduce the time complexity from O(n³) to somewhere O(n²) or O(n). That is our motive. So we need to remove the repetitive approach, repetitive things.
- As I can see in the nested for loop, sub_array is equal to a squared[i:j], which also takes O(n), and sum_sub_array is equal to sum(sub_array), which also takes O(1). So we are calculating every time. We need to reduce this. First we'll focus on this one.
- Focus. Same for I'll initiate a variable n, where n is equal to len(A).
- Next we will same initiate as above. count_sub_array = 0.
- Same for loop as above. For i in range(n),
- Now inside this loop we will initiate a variable sub_array_sum = 0.
- Now that follows for j in range(i + 1, n + 1).
- We'll update the sub_array_sum += A[j-1].
- If sub_array_sum < B, we will add a one count to the count_sub_array += 1.
- Now outside the loop, we will return the count_sub_array. 








