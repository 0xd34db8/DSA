### Algorithm

- Create a variable to store the previously visited node, initially set to null.

- Perform a recursive inorder traversal starting from the root.

- Traverse the left subtree. If it returns false, propagate the false result upwards.

- Check the current node against the previously visited node. If the current node value is less than or equal to the previous value, return false.

- Update the previously visited node to be the current node.

- Traverse the right subtree and return its result.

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

        // (step 3)
        if(prev != nullptr && prev->val >= root->val)
            return false;

        // preserve root before going right (step 1)
        prev = root;

        // (step 2)
        return isValidBST(root->right);
    }
```
