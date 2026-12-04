A simple approach would be inserting the nodes of one BST into another, but this approach is not necessarily optimal.

- Inserting `m` nodes into a BST with `n` nodes takes `O(m log(n+m))` on average.
- Worst case: `O(m(n+m))` with an unbalanced BST.

A more efficient approach:

1. Inorder traversal of both BSTs → two sorted arrays.
2. Merge the sorted arrays → `O(n+m)`.
3. Optionally, construct a balanced BST from the merged array → still `O(n+m)`.

### Optimal

1.

```cpp
void inorder(vector<int>& arr, Node* root){
    if(root == nulltpr)
        return;

    inorder(arr, root->left);
    arr.push_back(root->val);
    inorder(arr, root->right);
}
```

2.

```cpp
vector<int> mergeArray(vector<int> a, vector<int> b){
    vector<int> ans(a.size() + b.size());

    int i = 0, j = 0;
    int k = 0;

    while(i < a.size() && j < b.size()){
        if(a[i] < b[j]){
            ans[k++] = a[i];
            i++;
        }

        else{
            ans[k++] = a[i];
            j++;
        }

        while(j<b.size()){
            ans[k++] = b[j];
            j++;
        }

        return ans;
    }
}
```

```cpp
vector<int> merge(Node *r1, Node *r2) {
    vector<int> bst1, bst2;

    inorder(bst1, r1);
    inorder(bst2, r2);

    vector<int> merged = mergeArray(bst1, bst2);
    return merged;
}
```
