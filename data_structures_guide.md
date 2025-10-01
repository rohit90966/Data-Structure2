
# 📚 Data Structures: Comprehensive Guide

## 🎯 Introduction to Data Structures

**What Are Data Structures?**  
A data structure is a specialized format for organizing, processing, storing, and retrieving data efficiently.  
The choice of data structure significantly impacts:

- **Time Complexity**: How fast operations execute  
- **Space Complexity**: How much memory is consumed  
- **Code Readability**: How maintainable the implementation is  
- **Algorithm Efficiency**: How well it scales with input size  

---

## Common Data Structure Categories

| Category       | Examples                          | Primary Characteristics |
|----------------|-----------------------------------|--------------------------|
| Linear         | Arrays, Linked Lists, Stacks, Queues | Sequential organization |
| Hierarchical   | Trees, Heaps                      | Parent-child relationships |
| Graph          | Directed/Undirected Graphs        | Network connections |
| Hash-based     | Hash Tables, Hash Maps            | Key-value pairing |
| Priority-based | Heaps, Priority Queues            | Ordered access |

---

## 🔹 Arrays

**Definition**  
An array is a contiguous block of memory storing elements of the same data type with direct index-based access.

**Key Characteristics**
- ✅ Fixed size (in most programming languages)
- ✅ Contiguous memory allocation
- ✅ Zero-based indexing (typically)
- ✅ Homogeneous elements (same data type)
- ✅ Cache-friendly (spatial locality)

**Memory Representation**  
```
Index:   0     1     2     3     4
Value:  [10]  [20]  [30]  [40]  [50]
Address: 100  104  108  112  116
```

**Time Complexity Analysis**

| Operation  | Best Case | Average Case | Worst Case | Notes |
|------------|-----------|--------------|------------|-------|
| Access     | Θ(1)      | Θ(1)         | Θ(1)       | Direct index calculation |
| Search     | Ω(1)      | Θ(n)         | O(n)       | Linear search for unsorted |
| Insertion  | Ω(1)      | Θ(n)         | O(n)       | End insertion vs. shifting |
| Deletion   | Ω(1)      | Θ(n)         | O(n)       | End deletion vs. shifting |
| Update     | Θ(1)      | Θ(1)         | Θ(1)       | Direct index access |

**Space Complexity**: `O(n)` for `n` elements  

**Pros and Cons**  

| Advantages | Disadvantages |
|------------|---------------|
| ✅ Fast random access | ❌ Fixed size |
| ✅ Memory efficiency | ❌ Costly insertions/deletions |
| ✅ Cache performance | ❌ Memory fragmentation |
| ✅ Simple implementation | ❌ Wasted space if overallocated |

**Code Example (Python)**  
```python
arr = [10, 20, 30, 40, 50]

# Access
print(arr[2])  # Output: 30

# Search
print(30 in arr)  # Output: True

# Insertion (costly)
arr.insert(2, 25)  # [10, 20, 25, 30, 40, 50]

# Deletion (costly)
arr.pop(3)  # [10, 20, 25, 40, 50]
```
---

## 🔹 Linked Lists

**Definition**  
A linked list is a linear collection of nodes where each node contains data and a reference to the next node in the sequence.

**Types of Linked Lists**
- Singly Linked List: Each node points to next node only  
- Doubly Linked List: Nodes point to both next and previous  
- Circular Linked List: Last node points back to head  
- Circular Doubly Linked List: Combines both features  

**Node Structure (Python)**  
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None  # For singly linked
```

**Memory Representation**
```
Head → [10|•] → [20|•] → [30|•] → [40|•] → None
       1004     2016     3056     4080
```

**Time Complexity Analysis**

| Operation  | Best Case | Average Case | Worst Case | Notes |
|------------|-----------|--------------|------------|-------|
| Access     | Ω(1)      | Θ(n)         | O(n)       | Head access vs. traversal |
| Search     | Ω(1)      | Θ(n)         | O(n)       | Head element vs. traversal |
| Insertion  | Θ(1)      | Θ(1)         | Θ(1)       | With pointer reference |
| Deletion   | Θ(1)      | Θ(1)         | Θ(1)       | With pointer reference |
| Update     | Ω(1)      | Θ(n)         | O(n)       | Head vs. traversal |

**Pros and Cons**  

| Advantages | Disadvantages |
|------------|---------------|
| ✅ Dynamic size | ❌ No random access |
| ✅ Efficient insertions/deletions | ❌ Extra memory for pointers |
| ✅ No memory waste | ❌ Poor cache performance |
| ✅ Flexible growth | ❌ Complex implementation |

**Code Example (Python)**  
```python
class ListNode:
    def __init__(self, val=0):
        self.val = val
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None
    
    def insert_at_head(self, val):
        new_node = ListNode(val)
        new_node.next = self.head
        self.head = new_node
    
    def search(self, target):
        current = self.head
        while current:
            if current.val == target:
                return True
            current = current.next
        return False
```

---

## 🔹 Stacks

**Definition**  
A stack is a **LIFO (Last-In-First-Out)** data structure where elements are added and removed from the same end.

**Key Operations**
- `push()`: Add element to top
- `pop()`: Remove element from top
- `peek()`: View top element
- `isEmpty()`: Check if stack is empty

**Time Complexity**

| Operation | Complexity |
|-----------|------------|
| Push      | O(1) |
| Pop       | O(1) |
| Peek      | O(1) |
| Search    | O(n) |

**Use Cases**
- Function call management  
- Undo/Redo functionality  
- Expression evaluation  
- Backtracking algorithms  

---

## 🔹 Queues

**Definition**  
A queue is a **FIFO (First-In-First-Out)** data structure.

**Key Operations**
- `enqueue()`: Add element to rear  
- `dequeue()`: Remove element from front  
- `front()`: View front element  
- `isEmpty()`: Check if queue is empty  

**Variations**
- Simple Queue  
- Circular Queue  
- Priority Queue  
- Deque  

**Time Complexity**

| Operation | Complexity |
|-----------|------------|
| Enqueue   | O(1) |
| Dequeue   | O(1) |
| Front     | O(1) |
| Search    | O(n) |

**Use Cases**
- Task scheduling  
- Breadth-First Search  
- Resource sharing  
- Print spooling  

---

## 🔹 Trees

**Definition**  
A tree is a hierarchical data structure with a root value and subtrees.

**Common Types**
- Binary Tree  
- Binary Search Tree (BST)  
- AVL Tree  
- Red-Black Tree  
- B-Tree  
- Trie  

**Binary Search Tree Operations**

| Operation | Avg Case | Worst Case |
|-----------|----------|------------|
| Search    | O(log n) | O(n) |
| Insert    | O(log n) | O(n) |
| Delete    | O(log n) | O(n) |
| Traversal | O(n)     | O(n) |

**Tree Traversal Methods**
- In-order: Left, Root, Right  
- Pre-order: Root, Left, Right  
- Post-order: Left, Right, Root  
- Level-order: Breadth-first  

---

## 🔹 Hash Tables

**Definition**  
A hash table is a structure that maps **keys → values** using a hash function.

**Collision Resolution Methods**
- Chaining  
- Open Addressing (Linear, Quadratic, Double Hashing)  

**Time Complexity**

| Operation | Avg Case | Worst Case |
|-----------|----------|------------|
| Insert    | O(1)     | O(n) |
| Search    | O(1)     | O(n) |
| Delete    | O(1)     | O(n) |

**Use Cases**
- Database indexing  
- Caching systems  
- Symbol tables  
- Sets implementation  

---

## 🔹 Graphs

**Definition**  
A graph is a collection of nodes (**vertices**) connected by edges.

**Graph Types**
- Directed vs. Undirected  
- Weighted vs. Unweighted  
- Cyclic vs. Acyclic  
- Connected vs. Disconnected  

**Representations**
- **Adjacency Matrix**: 2D array  
- **Adjacency List**: Array of lists  

**Common Algorithms**

| Algorithm | Time Complexity | Use Case |
|-----------|-----------------|----------|
| BFS       | O(V + E)        | Shortest path (unweighted) |
| DFS       | O(V + E)        | Connectivity, cycles |
| Dijkstra  | O((V+E)log V)   | Shortest path (weighted) |
| Prim's    | O(E log V)      | Minimum spanning tree |

---

## 🔹 Heaps

**Definition**  
A heap is a specialized tree that satisfies **heap property**.

**Types**
- Min-Heap  
- Max-Heap  

**Operations Complexity**

| Operation | Complexity |
|-----------|------------|
| Insert    | O(log n) |
| Extract   | O(log n) |
| Peek      | O(1) |
| Heapify   | O(n) |

**Use Cases**
- Priority queues  
- Heap sort  
- Graph algorithms (Dijkstra, Prim)  
- Median maintenance  

---

## 📊 Comparative Analysis: Arrays vs. Linked Lists

| Feature           | Array | Linked List |
|-------------------|-------|-------------|
| Memory Allocation | Contiguous, fixed | Non-contiguous, dynamic |
| Access Time       | Θ(1) | Θ(n) |
| Insertion         | Θ(n) | Θ(1) |
| Deletion          | Θ(n) | Θ(1) |
| Memory Overhead   | None | Pointers per node |
| Cache Performance | Excellent | Poor |
| Implementation    | Simple | Complex |

---

## 🎯 When to Use Which Data Structure?

✅ **Use Arrays When:**
- Frequent random access  
- Size is fixed  
- Cache performance matters  

✅ **Use Linked Lists When:**
- Frequent insert/delete  
- Size unpredictable  

✅ **Use Stacks When:**
- LIFO behavior  
- Undo/Redo, DFS  

✅ **Use Queues When:**
- FIFO behavior  
- BFS, scheduling  

✅ **Use Trees When:**
- Hierarchical data  
- Fast search & insert  

✅ **Use Hash Tables When:**
- Fast key-value lookups  
- Cache or symbol table  

---

## 📈 Complexity Notation Recap

| Notation | Meaning | Example |
|----------|---------|---------|
| Big-O (O) | Upper bound | O(n) |
| Big-Θ (Θ) | Tight bound | Θ(1) |
| Big-Ω (Ω) | Lower bound | Ω(1) |

**Examples:**
- Array Access: Θ(1)  
- Linked List Access: O(n)  
- Binary Search: O(log n)  

---

📌 **End of Guide**
