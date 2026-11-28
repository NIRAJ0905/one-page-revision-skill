# One-Page Revision Sheet: Binary Search Trees (BST)

### 1. Key Definitions & Core Concepts
- **BST Invariant:** For every node $N$, all keys in the **left subtree $< N.\text{key}$** and all keys in the **right subtree $> N.\text{key}$**.
- **Tree Height ($h$):** Number of edges on the longest path from root to leaf; governs time complexity of all BST operations.
- **Inorder Successor:** The **smallest key in the right subtree** (leftmost node of right child); next larger element in sorted order.
- **Balanced BST:** Tree (e.g., AVL, Red-Black) enforcing $h = O(\log n)$ so operations stay logarithmic.
- **Degenerate (Skewed) BST:** Unbalanced tree where each node has only one child ($h = n - 1$), degrading performance to a linked list.

### 2. Essential Operations & Time Complexity
| Operation | Average (Balanced) | Worst Case (Skewed) | Space (Recursive) | Key Rule |
| :--- | :--- | :--- | :--- | :--- |
| **Search** | $O(\log n)$ | $O(n)$ | $O(h)$ | Compare target with current node; discard half |
| **Insert** | $O(\log n)$ | $O(n)$ | $O(h)$ | Always inserts as a **new leaf** at NULL pointer |
| **Delete** | $O(\log n)$ | $O(n)$ | $O(h)$ | 2-child case swaps with **inorder successor** |
| **Inorder Traversal** | $\Theta(n)$ | $\Theta(n)$ | $O(h)$ | Left $\rightarrow$ Root $\rightarrow$ Right yields **sorted order** |

### 3. Core Mechanisms: 3-Case Node Deletion
1. **Case 1 — Leaf Node (0 children):** Simply unlink and free the node (`parent.child = NULL`).
2. **Case 2 — Single Child (1 child):** Bypass the deleted node by connecting its parent directly to its sole child.
3. **Case 3 — Two Children:** Locate **inorder successor** (leftmost node in right subtree) $\rightarrow$ copy successor's key into target node $\rightarrow$ recursively delete successor (guaranteed to have $\le 1$ child).

### 4. Common Exam Traps & Misconceptions
- **Trap:** Checking only `node.left < node < node.right` to verify a valid BST. $\rightarrow$ **Fix:** *Every* node in the left subtree (even deep right-children of the left child) must be $< \text{root}$.
- **Trap:** Assuming BST search is always $O(\log n)$. $\rightarrow$ **Fix:** Inserting sorted keys ($1, 2, 3, 4$) creates a skewed chain with **$O(n)$** worst-case time.
- **Trap:** Thinking an inorder successor can have two children. $\rightarrow$ **Fix:** Because it is the leftmost node in the right subtree, its left child is always `NULL`.

### 5. Rapid Self-Check
1. What output order does an **Inorder traversal** produce on a valid BST?
2. What is the worst-case time complexity to search for a key in a 1,000-node un-balanced BST?
3. When deleting a node with two children, which two candidate nodes can replace its key without breaking the BST property?
4. Why does inserting keys `[10, 20, 30, 40, 50]` in order degrade BST efficiency?

**Answer Key:** **1.** Strictly ascending sorted order | **2.** $O(n)$ ($1,000$ comparisons) | **3.** Inorder successor (min of right subtree) or Inorder predecessor (max of left subtree) | **4.** It forms a right-skewed chain of height $h = n - 1 = 4$.
