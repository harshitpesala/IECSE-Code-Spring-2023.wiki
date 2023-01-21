# Introduction to Time Complexities
Thinking of an efficient algorithm to solve a problem is one of the hardest tasks in competitive programming. Assessing your algorithm's efficiency is of upmost importance. This is where Time complexities are useful. They help us decide whether certain algorithms can solve the problem within the required time and space constraints. Time Complexity is one of the most important metrics of comparison for Algorithms.

For example consider two different sorting algorithms, bubble and quick sort. [Bubble Sort](https://www.geeksforgeeks.org/bubble-sort/) has a time complexity of O(N2) whereas [Quick Sort](https://www.geeksforgeeks.org/quick-sort/) has a complexity of O(NlogN). Thus, we conclude that quick sort is more efficient than bubble sort. We will get into Big O notation later in this tutorial.

A lot of you must have faced an issue by now where your code passes some of the test cases, and for some you get an error called TLE (Time Limit Exceeded). This is caused by non-efficient code. Every testcase comes with a time limit. Your code needs to produce an output for the given test case in that time limit for it to pass the case. If you encounter this error you need to make your code more efficient. Let us look at a sample code to understand complexities better.

## Example
``` cpp 
int func(int n)
{
    int sum=0;              //line 1
    for(int i=0;i<n;i++)    //line 2
        sum += i;           //line 3
    return sum;             //line 4
}
```
Let us now compute the number of times a statement is executed for each call of the function.

Line 1 and Line 4 are single statements and hence execute in one unit of time each.

Line 2 has a for loop which executes two statements, a check statement and an increment statement. The check statement runs exactly n+1 times (It stops once the condition is false). The increment statement runs for exactly n times. This line contributes 2n + 1 to the total runtime.

Line 3 has two operations, addition and assignment. Each of these operations takes 1 unit time each. Since the loop runs n times, this line contributes 2n to the total runtime.

So, the total runtime can be written as a function of the input size n. The function would be

f(n) = 4n + 3

We can see that the function is linear with respect to the input size n.

Similarly now lets look at Bubble Sort:
``` cpp 
void bubbleSort(int arr[], int n)  
{  
    int i, j;                               //line1
    for (i = 0; i < n-1; i++)               //line2
    {                                       //line3
        for (j = 0; j < n-i-1; j++)         //line4
        {                                   //line5
            if (arr[j] > arr[j+1])          //line6
                swap(&arr[j], &arr[j+1]);   //line7
        }                                   //line8
    }  
}
```
Here n is the size of the array.

Let us now compute the number of times a statement is executed for each call of the function.

Line 1 is a single statement and hence executes in one unit of time each.

Line 2 has a for loop which executes another for loop. So for every execution of the first for loop, the second for loop is executed. The second for loop, at most will run n-1 times for each execution of the first for loop.

The first for loop is executed n times. For each time the first for loop is executed, the second for loop, at most, is executed n-1 times.

Thus the total runtime can be written as a function of the array size squared, i.e. n2.
## Big O Notation
Big O notation is used in Computer Science to describe the performance or complexity of an algorithm. Big O specifically describes the worst-case scenario, and can be used to describe the execution time required by an algorithm.

We use the Big O notation for analyzing algorithms because it gives us an upper bound, and we are mostly concerned with the worst case scenarios.

Let us look at the most common complexities to understand Big O better.
## O(1) or Constant Time
This is when the algorithm runs in constant time, i.e doesn't depend on the size of the input.
``` cpp
 int start = 10;
 int end = 20;
 int mid;
 mid = (start + end)/2;
```
## Ο(N2) or Quadratic Time
This is when the runtime of the algorithm grows quadratically with respect to the size of the input. For example,
``` cpp
for(int i=0;i<n;i++)
{
    for(int j=0;j<n;j++)
        cout << i+j << endl;
}
```
## Ο(logN) or Logarithmic Time
This is when the algorithm breaks down into two subproblems in each step. For example, the binary search algorithm follows Ο(log N) complexity.
``` cpp 
int binsearch(int arr[],int low,int high)
{
    int mid = (low + high)/2;
    if(item == arr[mid])
        return mid;
    if(item > arr[mid])
        return binsearch(arr,mid+1,high);
    return binsearch(arr,low,mid-1);
}
```