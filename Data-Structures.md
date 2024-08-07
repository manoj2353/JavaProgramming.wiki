# Data Structures:
Java provides a rich collection of data structures, each serving different purposes and offering various functionalities. Here’s an overview of some of the most commonly used data structures in Java:

## 1. Arrays
An array is a basic data structure that can store a fixed-size sequential collection of elements of the same type.
>  int[] intArray = {1, 2, 3, 4, 5};   
>  String[] stringArray = {"Java", "Python", "C++"};
## 2. ArrayList
ArrayList is a resizable array implementation of the List interface. It allows dynamic resizing and provides methods to manipulate the size of the array.

> import java.util.ArrayList; 
> ArrayList<Integer> arrayList = new ArrayList<>();  
> arrayList.add(1);  
> arrayList.add(2);  
> arrayList.add(3);  
> System.out.println(arrayList);  // Output: [1, 2, 3]  
## 3. LinkedList
LinkedList implements both the List and Deque interfaces. It is a doubly-linked list and allows for constant-time insertions or removals.

> import java.util.LinkedList; 
> LinkedList<String> linkedList = new LinkedList<>(); 
> linkedList.add("Java"); 
> linkedList.add("Python");  
> linkedList.add("C++");  
> System.out.println(linkedList);  // Output: [Java, Python, C++]  
## 4. HashMap
HashMap implements the Map interface and provides a way to store key-value pairs. It allows null values and null keys.

> import java.util.HashMap;   
> HashMap<String, Integer> hashMap = new HashMap<>();  
> hashMap.put("Java", 1);  
> hashMap.put("Python", 2);   
> hashMap.put("C++", 3);  
> System.out.println(hashMap);  // Output: {Java=1, Python=2, C++=3}   
## 5. TreeMap
TreeMap implements the NavigableMap interface and is a Red-Black tree-based implementation. It maintains ascending order of its keys.
> import java.util.TreeMap;  

> TreeMap<String, Integer> treeMap = new TreeMap<>();  
> treeMap.put("Java", 1);  
> treeMap.put("Python", 2);  
> treeMap.put("C++", 3);   
System.out.println(treeMap);  // Output: {C++=3, Java=1, Python=2}  
## 6. HashSet
HashSet implements the Set interface and uses a hash table for storage. It does not allow duplicate elements.

> import java.util.HashSet;  

> HashSet<String> hashSet = new HashSet<>();  
> hashSet.add("Java");   
> hashSet.add("Python");  
> hashSet.add("C++");  
> System.out.println(hashSet);  // Output: [Java, Python, C++] (order may vary)   
## 7. TreeSet
TreeSet implements the NavigableSet interface and uses a TreeMap internally. It maintains ascending order of its elements.

> import java.util.TreeSet;  

> TreeSet<String> treeSet = new TreeSet<>();  
> treeSet.add("Java");  
> treeSet.add("Python");  
> treeSet.add("C++");   
> System.out.println(treeSet);  // Output: [C++, Java, Python]   
## 8. Stack
Stack is a subclass of Vector that implements a last-in-first-out (LIFO) stack of elements.

> import java.util.Stack;  

> Stack<Integer> stack = new Stack<>();  
> stack.push(1);  
> stack.push(2);  
> stack.push(3);   
> System.out.println(stack.pop());  // Output: 3   
## 9. Queue
Queue is an interface that is implemented by several classes including LinkedList and PriorityQueue. It follows first-in-first-out (FIFO) principle.

> import java.util.LinkedList;  
> import java.util.Queue;  

> Queue<Integer> queue = new LinkedList<>();   
> queue.add(1);  
> queue.add(2);  
> queue.add(3);   
> System.out.println(queue.poll());  // Output: 1  
## 10. PriorityQueue
PriorityQueue is an implementation of a priority queue, where elements are ordered according to their natural ordering or by a comparator provided at queue construction time.

> import java.util.PriorityQueue;   

> PriorityQueue<Integer> priorityQueue = new PriorityQueue<>();   
> priorityQueue.add(3);   
> priorityQueue.add(1);  
> priorityQueue.add(2);   
> System.out.println(priorityQueue.poll());  // Output: 1   
## 11. Deque
Deque (Double Ended Queue) is an interface that is implemented by ArrayDeque and LinkedList. It allows insertion and removal at both ends.

import java.util.ArrayDeque;
import java.util.Deque;

> Deque<Integer> deque = new ArrayDeque<>();  
> deque.addFirst(1);  
> deque.addLast(2);  
> deque.addFirst(3);   
> System.out.println(deque);  // Output: [3, 1, 2]  
### Summary
Java provides a wide variety of data structures to suit different needs. Here is a summary of their typical use cases:

Arrays: Fixed size, simple data storage.  
ArrayList: Dynamic array, random access.  
LinkedList: Frequent insertions and deletions.  
HashMap: Key-value pairs, fast lookup.  
TreeMap: Sorted key-value pairs.  
HashSet: Unique elements, fast access.  
TreeSet: Sorted unique elements.  
Stack: LIFO operations.  
Queue: FIFO operations.  
PriorityQueue: Elements with priority.  
Deque: Insertions and removals at both ends.  
Each data structure has its own strengths and weaknesses, so the choice of data structure should be based on the specific requirements of your application.






