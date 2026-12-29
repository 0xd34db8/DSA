### Declaration

```cpp
class heap {
    public:
        int arr[100];
        int size = 0;
```

### Insert at end

```cpp
    void insert(int val){

        // increase size & append the value at end
        size = size + 1;
        int index = size;
        arr[index] = val;

        // put the node at the right position (Max Heap)
        while(index > 1){
            int parent = index/2;

            if(arr[parent] < arr[index]) {
                swap(arr[parent], arr[index]);
                index = parent;
            }

            else
                return;
            }
        }
```

### Print

```cpp
    void print(){
        for(int i = 1; i<=size; ++i)
            cout << arr[i] << " ";

        cout<<endl;
    }

```

`}`

### Deletion

In a standard heap, deletion usually means deleting the root node.

```cpp
void delete(){
    // edge case
    if(size == 0){
        cout << "Nothing to delete" << endl;
        return;
    }
    // take leaf node and place it at the root, now there's one less node in the tree so decrease the size
    arr[1] = arr[size];
    size--;



    // put root node at correct position (Max Heap)
    int i = 1;
    while(i < size){
        int leftIndex = 2*i;
        int rightIndex = 2*i+1;

        if(leftIndex < size && arr[i] < arr[leftIndex]){
            swap(arr[i], arr[leftIndex]);
            i = leftIndex;
        }

        else if(rightIndex < size && arr[i] < arr[rightIndex]){
            swap(arr[i], arr[rightIndex]);
            i = rightIndex;
        }

        else
            return;
    }
}
```

### Usage

```cpp
int main(){
    heap h;

    h.insert(50);
    h.insert(55);
    h.insert(53);
    h.insert(52);
    h.insert(54);

    h.print();
}
```
