### Algorithm

- an emptry tree is a valid BST
- check left subtree:
  - Recursively check the left subtree.

Check right subtree:

- Compare the current node with the previously visited node to ensure strictly increasing order.
- Preserve the current root in prev.
- Recursively traverse the right subtree.
- Continue updating prev as inorder traversal progresses.

```cpp
private:
    TreeNode* prev = nullptr;

public:
    bool isValidBST(TreeNode* root) {
        // base case
        if(root == nullptr)
            return true;

        // check left subtree
        if(!isValidBST(root->left))
            return false;


        /* check right subtree*/

        // is current node is greater than the previously visited node? (step 3)
        if(prev != nullptr && prev->val >= root->val)
            return false;

        // update prev to the current node before going right (step 1)
        prev = root;

        // (step 2)
        return isValidBST(root->right);
    }
```
