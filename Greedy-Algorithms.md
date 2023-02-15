# Introduction to Greedy Algorithms
A greedy algorithm constructs a solution to the problem by always making a choice that looks the best at the moment. A greedy algorithm never takes back its choices, but directly constructs the final solution. For this reason, greedy algorithms are usually very efficient.
>Selecting the choice that seems to be the best at the moment at every step of your algorithm.

Greedy does not refer to a single algorithm, but rather a way of thinking that is applied to problems; there's no one way to do greedy algorithms. Hence, we use a selection of well-known examples to help you understand the greedy paradigm.
For example consider the [Fractional Knapsack Problem](https://www.geeksforgeeks.org/fractional-knapsack-problem/). The local optimal strategy is to choose the item that has maximum value vs weight ratio. This strategy also leads to a global optimal solution because we are allowed to take fractions of an item.

Note that not all greedy problems necessarily require mathematical proofs of correctness. It is often sufficient to intuitively convince yourself your algorithm is correct.

Greedy algorithms are often used to solve optimization problems: you want to maximize or minimize some quantity subject to a set of constraints. For example:
* Maximize the number of events you can attend, but do not attend any overlapping events.
* Minimize the number of jumps required to cross the pond, but do not fall into the water.
* Minimize the cost of all edges chosen, but do not disconnect the graph.

When you are trying to write a proof that shows that a greedy algorithm is correct, you often need to show two different results. First, you need to show that your algorithm produces a feasible solution, a solution to the problem that obeys the constraints. For example, when discussing the jumping problem, we needed to prove that the series of jumps the greedy algorithm found actually gave a legal path across the pond. Next, you need to show that your algorithm produces an optimal solution, a solution that maximizes or minimizes the appropriate quantity.

# Sorting
Simple algorithms for sorting an array work in O(n<sup>2</sup>) time. Such algorithms are short and usually consist of two nested loops. For example:
* [Selection Sort](https://www.geeksforgeeks.org/selection-sort/)
* [Bubble Sort](https://www.geeksforgeeks.org/bubble-sort/)

The C++ standard library contains the function sort that can be easily used for sorting arrays and other data structures. There are many benefits in using a library function in a contest. First, it saves time because there is no need to implement the function. Second, the library implementation is certainly correct and efficient: it is not probable that a home-made sorting function would be better.

The following code sorts a vector in increasing order:
```C++
vector<int> v = {4,2,5,3,5,8,3};
sort(v.begin(),v.end());
```
After the sorting, the contents of the vector will be [2,3,3,4,5,5,8]. The default sorting order is increasing, but a reverse order is possible as follows:
```C++
sort(v.rbegin(),v.rend());
```
An ordinary array can be sorted as follows:
```C++
int n = 7; // array size
int a[] = {4,2,5,3,5,8,3};
sort(a,a+n);
```
The following code sorts the string s:
```C++
string s = "monkey";
sort(s.begin(), s.end());
```