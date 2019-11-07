**Sliding window pattern**
***


Array or LinkedList
Used to find or calculate something among all the contiguous subarrays (or sublists) of a given size

Problem 1:
Given an array, find the average of all contiguous subarrays of size ‘K’ in it.
Array: [1, 3, 2, 6, -1, 4, 1, 8, 2], K=5

For this problem we need to find
sum(1,2,3,6,-1)/5 =2.2
sum(3,2,6,-1,4)/5 =2.8
sum(2,6,-1,4,1)/5 =2.4
--goes on
So in sliding window reuse the sum. For example   
sum(1,2,3,6,-1)/5 =2.2   
Then for next cycle instead of calculating sum(3,2,6,-1,4)/5 =2.8, reuse previous sum(1,2,3,6,-1) - firstlement(1)  

Algo:
Have 2 variables windowStart=0, windowSum=0   
Create result array of size K-1 to store intermediate results
Start Loop from int windowend =0 ;windowEnd <array length
           widowSum+=arr[windowEnd]
           if(windowEnd >= (K-1)){ //we reached from 0 to 4
             result[windowStart] = windowSum/K;
             widowSum-=arr[windowStart]; //delete the previous

            } 






