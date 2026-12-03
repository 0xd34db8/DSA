## Optimal (Recursive) $O(n) O(h)$

First element is the root
Next element belongs to the left (and it must be smaller than root, so the bound is the root)

Once we hit a value greater than the root, we put it into the right subtree

```cpp
    TreeNode* build(vector<int>& preorder, int& i, int bound) {
        // base case (if all elements done || exceeded)
        if (i == preorder.size() || preorder[i] > bound)
            return nullptr;

        // create current node
        TreeNode* root = new TreeNode(preorder[i++]);

        root->left = build(preorder, i, root->val);

        // right subtree's values can be upto parent's upper bound
        root->right = build(preorder, i, bound);

        return root;
    }
```

```cpp
TreeNode* bstFromPreorder(vector<int>& preorder) {
        int i = 0;
        return build(preorder, i, INT_MAX);
    }
```

### Dry Run

Look at these two lines:

```
root->left = build(preorder, i, root->val);
root->right = build(preorder, i, bound);
```

- **Left call:** Updates the bound to the current node's value.
- **Right call:** Inherits the parent's bound.

Let's dry-run this:

```
preorder = [8, 5, 1, 7, 10, 12]
```

**1. Create root = 8**

```
build(preorder, i, INT_MAX);
```

Current bound = `INT_MAX`.

**2. Create node = 5**

Since `5 < 8`, it enters the left subtree.

```
build(preorder, i, 8);
```

Current bound = `8`.

**3. Create node = 1**

Since `1 < 5`, it enters the left subtree of 5.

```
build(preorder, i, 5);
```

Current bound = `5`.

**4. Next element = 7**

Here's where it gets interesting.

Our current bound is `5`.

```
if (preorder[i] > bound)
    return nullptr;
```

Since `7 > 5`, we return `nullptr`.

But WHICH recursive call returns?

The call responsible for building the left subtree of node `5`.

Execution goes back to:

```
root->left = build(preorder, i, root->val);
root->right = build(preorder, i, bound);
```

We're now back at node `5`.

Its right subtree gets constructed with the inherited bound `8`.

```
build(preorder, i, 8);
```

Since `7 < 8`, it becomes the right child of 5.

### **Visualization**

![Visualization](..\images\bstFromPreorder.png)

**NOTE:** `bound` isn't globally modified. Each recursive call receives its own copy of the integer. The recursion stack preserves the previous bounds automatically.

## Iterative (BruteForce) $O(n^2)$

```
 1) first element is always root

 2) start from 1 (because 0th element was already assigned as root) and traverse the whole array
     - Case A: New value is smaller than current node
             Check whether the left child is empty
                - if so:
                    Create a new node.
                    Attach it as the left child.
                    break out the infinite while loop and move to the next element in the array.

                - if not:
                    Move to the existing left child and continue searching for an insertion position.


    - Case B: New value is larger than current node
```

```cpp
    TreeNode* bstFromPreorder(vector<int>& preorder) {

        // first element is always root
        TreeNode* root = new TreeNode(preorder[0]);

        // start from 1 because 0th element was already assigned as root
        for (int i = 1; i < preorder.size(); ++i) {
            TreeNode* curr = root;

            while (true) {
                if (preorder[i] < curr->val) {

                    if (curr->left == nullptr) {
                        curr->left = new TreeNode(preorder[i]);
                        break;
                    }
                    curr = curr->left;
                }
                else {
                    if (curr->right == nullptr) {
                        curr->right = new TreeNode(preorder[i]);
                        break;
                    }
                    curr = curr->right;
                }
            }
        }

        return root;
    }
```
