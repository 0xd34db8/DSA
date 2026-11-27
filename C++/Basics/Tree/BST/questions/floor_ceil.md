### What is Floor Ceil?

**Example 1**

    Input: root = [8, 4, 12, 2, 6, 10, 14], key = 5

    Output: [4, 6]

Explanation: We are looking for the floor and ceil of 5. The largest number in the tree that is smaller than or equal to 5 is 4. The smallest number in the tree that is greater than or equal to 5 is 6.

**Example 2**

    Input: root = [8, 4, 12, 2, 6, 10, 14], key = 8

    Output: [8, 8]

Explanation: We search for the key 8. Because 8 exactly exists in the tree, both the floor and the ceil are exactly 8.

### Optimal

Algorithm

- Initialize two variables to track the floor and ceil, both set to -1.

- Start a loop that continues as long as your current node pointer is not null.

- If the current node value perfectly matches the key, then this value acts as both the floor and the ceil. Record it and immediately exit the loop.

- If the current node value is strictly less than the key, it is a valid candidate for the floor. Update your floor variable. To find a closer number, move your pointer to the right child.

- If the current node value is strictly greater than the key, it is a valid candidate for the ceil. Update your ceil variable. To find a closer number, move your pointer to the left child.

- Return floor & ceil.

```cpp
vector<int> floorCeilOptimized(node *root, int val)
{
    int floor;
    int ceil;
    node *temp = root;

    // runs until we hit the bottom of the tree
    while (root != nullptr)
    {
        // if exact value found
        if (temp->data == val)
        {
            floor = temp->data;
            ceil = temp->data;
            break;
        }

        // smaller found
        if (temp->data < val)
        {
            // save and move to find larger value
            floor = temp->data;
            temp = temp->right;
        }
        // larger found
        else
        {
            ceil = temp->data;
            temp = temp->left;
        }
    }
    return {floor, ceil};
}

// O(H)
// O(1)
```

### Bruteforce

Algorithm

- Create an empty array to store the sorted values.

- Perform a standard recursive inorder traversal (visiting the left child, then the current node, then the right child) to push all tree values into the array.

- Initialize the floor and ceil variables to -1.

- Scan the sorted array from start to finish.

- While scanning, if you find a number less than or equal to the key, update the floor variable.

- The very first time you find a number greater than or equal to the key, set the ceil variable and stop searching.

```cpp
void inOrder(node *root, vector<int> &scanned)
{
    if (root == nullptr)
        return;

    inOrder(root->left, scanned);
    scanned.push_back(root->data);
    inOrder(root->right, scanned);
}

vector<int> floorCeil(node *root, int val)
{

    vector<int> scanned;
    inOrder(root, scanned);
    int floor = -1;
    int ceil = -1;

    for (int i = 0; i < scanned.size(); ++i)
    {
        if (scanned[i] <= val)
            floor = scanned[i];
        if (scanned[i] >= val)
        {
            ceil = scanned[i];
            break;
        }
    }

    return {floor, ceil};
}

// O(N)
// O(N)
```
