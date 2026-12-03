### Optimized

```cpp
void flatten(TreeNode* root) {
        TreeNode* curr = root;

        while (curr != nullptr) {
            if (curr->left != nullptr) {
                TreeNode* prev = curr->left;

                // Find rightmost node in left subtree
                while (prev->right != nullptr)
                    prev = prev->right;

                // Connect original right subtree
                prev->right = curr->right;

                // Move left subtree to right
                curr->right = curr->left;
                curr->left = nullptr;
            }

            curr = curr->right;
        }
    }
```

1. Start from the root.

2. For every node with a left child:
   find the rightmost node of its left subtree
   connect its right pointer to the original right subtree

3. Move the left subtree to the right:
   set right pointer to left child
   remove left pointer

4. Move to the next right node and repeat.

#### Detailed Explanation

Suppose we have this tree:

```plaintext
    (1)
    / \
  (2) (5)
  / \   |
(3) (4) (6)
```

The desired result is:

```plaintext
1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

- Every node's `left` pointer must become `nullptr`.

- `curr` tracks the node we're currently processing.

- We traverse the tree using its `right` pointers.

**Iterate through the tree:**

```
while (curr != nullptr) {
```

Continue until we reach the end of the flattened tree.

**Check whether a left subtree exists:**

```
if (curr->left != nullptr) {
```

If there is no left child, there's nothing to rearrange.

Otherwise, we need to move the entire left subtree to the right.

**Find the rightmost node of the left subtree:**

```
TreeNode* prev = curr->left;

while (prev->right != nullptr)
    prev = prev->right;
```

We start at the left child and keep moving right until we reach a node whose `right` pointer is `nullptr`.

Why?

Because we need to attach the original right subtree to the END of the left subtree.

For example:

```
       1
      / \
     2   5
    / \
   3   4
```

Starting from `curr->left`:

```
prev = 2
prev = 4
```

Now `prev->right == nullptr`.

We've found the rightmost node.

### **Step 5: Attach the original right subtree**

```
prev->right = curr->right;
```

Before:

```
       1
      / \
     2   5
    / \
   3   4
```

After:

```
       1
      / \
     2   5
    / \
   3   4
        \
         5
```

Node `4` now points to the original right subtree.

**Important:** We haven't moved anything yet. We've just connected the two subtrees.

### **Step 6: Move the left subtree to the right**

```
curr->right = curr->left;
curr->left = nullptr;
```

First:

```
curr->right = curr->left;
```

The left subtree becomes the right subtree.

Then:

```
curr->left = nullptr;
```

We remove the left pointer, as required by the problem.

Result:

```
    1
     \
      2
     / \
    3   4
         \
          5
```

### **Step 7: Move to the next node**

```
curr = curr->right;
```

Move forward along the right pointers.

Since we've rearranged the tree, following `right` now effectively traverses the flattened preorder sequence.

## **3. Complete dry run**

Consider:

```
       1
      / \
     2   5
    / \   \
   3   4   6
```

**Iteration 1 — curr = 1**

- Left subtree exists.
- Find rightmost node: `4`.
- Connect `4->right = 5`.
- Move left subtree to right.
- Set `1->left = nullptr`.

```
1
 \
  2
 / \
3   4
     \
      5
       \
        6
```

**Iteration 2 — curr = 2**

- Left subtree exists.
- Find rightmost node: `3`.
- Connect `3->right = 4`.
- Move left subtree to right.
- Set `2->left = nullptr`.

```
1
 \
  2
   \
    3
     \
      4
       \
        5
         \
          6
```

**Iteration 3 — curr = 3**

- No left subtree.
- Move right.

**Iterations 4–6:** Nodes `4`, `5`, `6` have no left subtrees. Just advance.

Final flattened tree

```
1 → 2 → 3 → 4 → 5 → 6
```

## **4. Why does this produce preorder traversal?**

Preorder is:

```
Root → Left → Right
```

At every node:

1. Keep the root where it is.
2. Move its left subtree immediately after it.
3. Attach its original right subtree after the left subtree.

This preserves the order:

```
Root → Entire Left Subtree → Entire Right Subtree
```

Repeating this operation at every node produces preorder traversal.

## **5. Complexity analysis**

| Complexity | Value | Reason                                                                          |
| ---------- | ----- | ------------------------------------------------------------------------------- |
| Time       | O(N)  | Each node is processed, and rightmost nodes are traversed during rearrangement. |
| Space      | O(1)  | Only two pointers, `curr` and `prev`, are used.                                 |

**One important observation:** This is a Morris-style tree transformation. It avoids recursion and an auxiliary stack by modifying pointers directly.

The real trick to remember:

**Find the rightmost node of the left subtree → attach original right subtree → move left subtree to the right → continue.**

### BruteForce

```cpp
// 1)
    void preorder(TreeNode* root, vector<TreeNode*>& arr) {
        if (root == nullptr)
            return;

        arr.push_back(root);
        preorder(root->left, arr);
        preorder(root->right, arr);
    }



    void flatten(TreeNode* root) {
        if (root == nullptr)
            return;

        vector<TreeNode*> arr;
        preorder(root, arr);
// 2)
        for (int i = 0; i < arr.size() - 1; ++i) {
            arr[i]->left = nullptr;
            arr[i]->right = arr[i + 1];
        }

//3)
        // Last node
        arr.back()->left = nullptr;
        arr.back()->right = nullptr;
    }
```

1. get preorder traversal

2. for every element:
   remove left pointer
   set right pointer to next element

3. for last element:
   remove both pointers
