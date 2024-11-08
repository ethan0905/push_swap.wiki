### Title: Intelligence Insertion Sort (IIS) applied to a variant of the Tower of Hanoi problem using two stacks.

![hanoi](https://github.com/user-attachments/assets/15985321-b9a9-402c-a67d-3b1e1ed819af)










#### Abstract

The Tower of Hanoi problem is a classic puzzle often used to illustrate recursive algorithms. Traditional solutions employ three stacks (or rods) to move disks from one rod to another under strict constraints. This study examines a variant involving only two stacks, presenting unique challenges in disk placement and optimization due to space limitations and restricted movement. We propose the Intelligence Insertion Sort (IIS) algorithm to tackle this two-stack version efficiently, inspired by the need for minimal and ordered transfers. We analyze the IIS algorithm against traditional sorting algorithms like Bubble Sort, Quick Sort, Insertion Sort, Radix Sort, and Merge Sort, demonstrating the efficiency of IIS in minimizing moves while maintaining sorted order. This paper illustrates IIS's application in memory management and sorting within constrained environments.


#### 1. Introduction

The Tower of Hanoi problem traditionally involves three stacks and a set of disks of decreasing size that must be moved from one initial stack to a target stack. The objective is to transfer all disks while adhering to specific rules regarding disk size hierarchy. However, when restricted to two stacks, the absence of an intermediary stack demands a novel approach to maintain ordered disk transfers without excessive temporary moves.

To solve this variant efficiently, we introduce Intelligence Insertion Sort (IIS). This approach leverages the principles of insertion sort with a "push" and "swap" mechanism tailored for stacks, maintaining a sorted sequence with minimal temporary moves. We evaluate IIS by comparing it with established sorting algorithms to highlight its advantages in scenarios where resource limitations are critical.



#### 2. Problem Definition
<img width="711" alt="Screenshot 2024-11-08 at 11 13 11" src="https://github.com/user-attachments/assets/632bb882-bff3-41eb-8932-c52933d51c01">

sa : swap a - swap the first 2 elements at the top of stack a. Do nothing if there is only one or no element).
sb : swap b - swap the first 2 elements at the top of stack b. Do nothing if there is only one or no element).
ss : sa and sb at the same time.
pa : push a - take the first element at the top of b and put it at the top of a. Do nothing if b is empty.
pb : push b - take the first element at the top of a and put it at the top of b. Do nothing if a is empty.
ra : rotate a - shift up all elements of stack a by 1. The first element becomes the last one.
rb : rotate b - shift up all elements of stack b by 1. The first element becomes the last one.
rr : ra and rb at the same time.
rra : reverse rotate a - shift down all elements of stack a by 1. The last element becomes the first one. 7 Push_swap Because Swap_push isn’t as natural
rrb : reverse rotate b - shift down all elements of stack b by 1. The last element becomes the first one.
rrr : rra and rrb at the same time.

Temporary Storage: Disks can be moved back to Stack A when necessary, but the goal is to minimize such redundant moves.

The problem resembles the challenges found in sorting algorithms but requires stack-specific adjustments to meet the constraints effectively.


#### 3. Intelligence Insertion Sort (IIS) Approach
3.1 Overview
The IIS algorithm applies the principles of insertion sort to disk placement within stacks, utilizing a "push-swap" mechanism inspired by stack-based sorting algorithms. By moving disks in a way that resembles insertion sorting, IIS maintains an ordered sequence with minimal backtracking, optimizing for scenarios where only two stacks are available.

3.2 Algorithm Design

The IIS algorithm follows these primary steps:

1. Initialization: Begin with all disks in random order in StackA. (different from Tower of Hanoi where you start in descending order)
2. Pre-sorting: PushB and RotateB (pb rb) all the numbers from the StackA to the StackB if < to the median number of the final solved stack. Else, simply Push-B (pb).
3. Best move thinking: The program checks for each n of StackB, how many moves will it take to sort StackB[n] at the right spot on StackA. It identifies the shortest sequence of moves needed for each item.
4. Execute the best number: The program will autonomously execute the best number to sort, that requires the least amount of moves.
5. Completion: Repeat the operation until there is no number left in StackB. StackA is now fully sorted.


3.3 Pseudocode

```
// 1. Initialization
Initialize StackA with disks in random order
Initialize an empty StackB

// 2. Pre-sorting
median_value = calculate_median(StackA)  // Find the median of StackA
for each number in StackA:
    if number < median_value:
        pushB(StackB, pop(StackA))   // pb: Push to StackB if less than median
        rotateB(StackB)              // rb: Rotate StackB after each push
    else:
        pushB(StackB, pop(StackA))   // pb: Push to StackB without rotation if >= median

// 3. Best move thinking
while StackB is not empty:
    best_move = null
    best_move_cost = infinity

    for each number n in StackB:
        move_cost = calculate_move_cost(n, StackA)  // Calculate moves required to place n in sorted position in StackA
        if move_cost < best_move_cost:
            best_move = n
            best_move_cost = move_cost

    // 4. Execute the best number
    execute_move(best_move, StackA, StackB)  // Execute the series of moves for the selected number from StackB to StackA

// 5. Completion
// Repeat the above steps until StackB is empty and StackA is fully sorted.
```



#### 4. Benchmark Comparison of Sorting Algorithms

To evaluate the effectiveness of IIS, we compared its performance against established sorting algorithms: Bubble Sort, Quick Sort, Insertion Sort, Radix Sort, and Merge Sort. Each algorithm was adapted to work in a two-stack environment where moves are minimized, but they maintain their inherent sorting properties.

4.1 Experimental Setup

We performed a benchmark on a sample of \( n \) disks, measuring the number of moves and time complexity for each algorithm:

1. Bubble Sort: Implements iterative comparisons and swaps between stacks.
2. Quick Sort: Uses partitioning by selecting pivot disks and recursive stack transfers.
3. Radix Sort: Organizesintegers by bits, simulating "buckets" using stack structures.
4. Merge Sort: Divides disks into smaller sub-stacks, recursively merging back in sorted order.
5. Insertion Sort: Iteratively builds a sorted section by picking the disk at the top of an unsorted stack and placing it in the correct position.


4.2 Results and Discussion
<img width="752" alt="Screenshot 2024-11-08 at 11 12 51" src="https://github.com/user-attachments/assets/5a9662c6-2bc1-4c0e-a461-75da3e04a3fe">


4.3 Summary

The IIS algorithm demonstrated superior performance in terms of minimal move count and reduced redundancy, particularly for smaller sets of disks. Bubble Sort and Merge Sort had increased move counts due to iterative swaps and partition merging, respectively. Quick Sort performed well for a moderate number of disks but became less efficient as the number of disks increased without an additional intermediary stack. Radix Sort, while effective with numerous disks and varied sizes, was hindered by the limited stack space and additional sorting "passes." Insertion Sort showed moderate efficiency, as it only inserts the first available disk from Stack A without optimizing placement, resulting in higher move counts.



#### 5. Complexity Analysis

5.1 Time Complexity

The IIS algorithm reduces the number of moves by eliminating unnecessary swaps, resulting in a time complexity of O(n2) for n disks. Although this is comparable to Bubble Sort in terms of time complexity, the move count is significantly optimized due to IIS's ordered insertion mechanism.


5.2 Space Complexity

IIS requires only the two stacks provided, maintaining an auxiliary space complexity of O(1).



#### 6. Applications and Discussion

The IIS algorithm has significant implications beyond the Tower of Hanoi problem, especially in areas within constrained memory environments such as AI. 

In robotics, IIS could optimize task planning where robots handle stacked objects within limited space, as seen in automated warehousing and manufacturing.
For superintelligence systems, IIS's efficient sorting approach can inspire decision-making algorithms that prioritize actions and minimize redundancies under resource constraints. 

The benchmark results suggest that IIS can provide efficient sorting capabilities where traditional algorithms struggle with move count optimization in a restricted two-stack setup.



#### 7. Conclusion

We presented an intelligence-based insertion sort approach for solving a two-stack variant of the Tower of Hanoi problem. Compared to other sorting algorithms, IIS minimizes moves effectively, demonstrating a practical application of insertion sort principles to stack-based sorting under constraints. Future work could explore enhancements to IIS or its adaptation for larger disk sets, additional stack constraints, or other memory-restricted environments.



#### 8. Future Work

Further research could focus on extending IIS to variants with more complex constraints or exploring hybrid algorithms that combine IIS with quicksort-like partitioning for larger data sets. Adapting IIS to handle other constrained sorting problems beyond stack-based environments could also yield interesting results.


#### References

1. D.E. Knuth, The Art of Computer Programming, Vol. 3: Sorting and Searching, Addison-Wesley, 1998.
2. H.S. Wilf, Algorithms and Complexity, Prentice Hall, 1986.
3. E. Horowitz and S. Sahni, Fundamentals of Data Structures, Computer Science Press, 1976.
