<h1>ARRAYS</h1>


Array is a data structure in which elements are stored in contigious memory location.

- Array contains elements of same data type.

- There are two types of arrays - static, dynamic

- Static arrays have fixed size

- Dynamic arrays are reziseable

<h3>Static arrays </h3>

In java arrays are static, the size of the array cannot change once declared. 


<h4>Array operations <h4>

- Accessing an element - O(1) 
- Traversing an array - O(N) where N is the length of the array

```java

public void traverseArray(int[] nums){
    int n = nums.length; //length is a property
    for(int i=0; i<n; i++){
        System.out.println(nums[i]);
    }
}

```

- Deleting an element at index i: 

    - Iterate from i+1 till end of the array and shift the elements to the left. 
    - Set the last element to zero and decrement length by 1
    - The worst case would be i=0, deleting the first element of the array so the time complexity is O(N), where N is size of the array.

```Java
public void deleteElementAtI(int nums[], int i){
    int n = nums.length
    for(int pos=i+1; pos<n;i++){
            nums[pos-1]=nums[pos];
    }
        nums[n-1]=0;
        n -= 1;
}
```

- Inserting an element at index i: 
    - Shift all the elements from i till the end of the array to the right.
    - Insert the new element at i'th index
    - At the worst case we may insert an element at index 0, so the time complexity is O(N) where N is the size of the array.

```Java
public voic insertElementAtI(int nums[], int i, int k){
    int n= nums.length;
    for(int pos=n-2; n>i; pos--){
        nums[pos]=num[pos-1];
    }
    nums[i]=k ; // where k is the value to be inserted at ith index
}
```

<h1> Questions to sovle <h1>

1. [Remove elements](https://leetcode.com/problems/remove-element/description/)
2. [Remove duplicates from sorted array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/description/)