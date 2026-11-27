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
