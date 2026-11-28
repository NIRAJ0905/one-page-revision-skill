# Notes: Binary Search Trees (BST)
A Binary Search Tree is a node-based binary tree where for every node N:
- All keys in N's left subtree are strictly less than N.key.
- All keys in N's right subtree are strictly greater than N.key.
- Both left and right subtrees must also be BSTs (no duplicate keys in standard BST).
Operations:
- Search(x): Start at root. If x == node.key return node; if x < node.key go left; else go right. Time: O(h), where h is tree height.
- Insert(x): Search for x until hitting a NULL child pointer, then attach new node there. Time: O(h).
- Delete(x): 3 cases: (1) Leaf node -> simply remove. (2) One child -> replace node with its single child. (3) Two children -> find inorder successor (minimum key in right subtree) or inorder predecessor, copy its key to node, and delete the successor.
- Traversals: Inorder (Left, Root, Right) visits keys in sorted ascending order! Preorder (Root, Left, Right) copies tree structure. Postorder (Left, Right, Root) deletes tree bottom-up.
- Complexity: Balanced BST (e.g., AVL, Red-Black) has height h = O(log n), so Search/Insert/Delete take O(log n). Skewed BST (inserting sorted data 1, 2, 3, 4, 5) degenerates into a linked list with h = O(n), making operations O(n).
