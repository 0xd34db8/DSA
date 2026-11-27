### Code

```cpp
private:
    int CountSmallest = 0;
    int CountLargest = 0;
    int kthSmallestVal = -1;
    int kthLargestVal = -1;

public:
    void kthSmallest(TreeNode* root, int k) {
        if (root == nullptr || kthSmallestVal >= k)
            return;

        kthSmallest(root->left, k);
        CountSmallest++;

        if (CountSmallest == k) {
            kthSmallestVal = root->val;
            return;
        }

        kthSmallest(root->right, k);
    }

    void kthLargest(TreeNode* root, int k) {
        if (root == nullptr || kthLargestVal >= k)
            return;

        kthLargest(root->right, k);
        CountLargest++;

        if(CountLarget == k){
            kthLargestVal = root->val;
            return;
        }

        kthLargest(root->left, k);
    }
```

### Explanation
