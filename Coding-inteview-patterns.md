**Sliding window pattern**
***


Array or LinkedList<br />
Used to find or calculate something among all the contiguous subarrays (or sublists) of a given size<br />

Problem 1:
Given an array, find the average of all contiguous subarrays of size ‘K’ in it.<br />
Array: [1, 3, 2, 6, -1, 4, 1, 8, 2], K=5<br />
For this problem we need to find<br />
sum(1,2,3,6,-1)/5 =2.2<br />
sum(3,2,6,-1,4)/5 =2.8<br />
sum(2,6,-1,4,1)/5 =2.4<br />
--goes on
So in sliding window reuse the sum. For example   <br />
sum(1,2,3,6,-1)/5 =2.2   <br />
Then for next cycle instead of calculating sum(3,2,6,-1,4)/5 =2.8, reuse previous sum(1,2,3,6,-1) - firstlement(1)  <br />
<br />
Algo:<br />
Have 2 variables windowStart=0, windowSum=0   <br />
Create result array of size K-1 to store intermediate results<br />
Start Loop from int windowend =0 ;windowEnd <array length<br />
           widowSum+=arr[windowEnd]<br />
           if(windowEnd >= (K-1)){ //we reached from 0 to 4<br />
             result[windowStart] = windowSum/K;<br />
             widowSum-=arr[windowStart]; //delete the previous<br />
<br />
            } <br />
<br />
Algorithm complexity : runtime O(N) and space O(N) <br />
<br />
Proble 2 : Maximum Sum Subarray of Size K<br />
Given an array of positive numbers and a positive number ‘k’, find the maximum sum of any contiguous subarray of size ‘k’.<br />
Input: [2, 1, 5, 1, 3, 2], k=3 <br />
Output: 9<br />
<br />
Same approach of sliding window. Instead of storing result,keep the maximum result <br/>
Time O(N) and space O(1) <br/>




