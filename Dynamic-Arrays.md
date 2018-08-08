
### Arrays
Arrays are data structures that help store multiple values of same data type in a single variable. The disadvantages are:
* The size of the array has to be given in advanced.
* It is not possible to remove and insert elements in the array.

To overcome these difficulties with a statistically allocated arrays, we use dynamic arrays. The STL has two implementations of dynamic arrays:
* List
* Vector

### Lists
Linked lists are implemented using a sequence of structures called nodes which contain data and a pointer to the next node. Such a list is called **singly linked list**. Each list has a head which is the first node in the list. The last node does not point to anything. In **doubly linked list**, the node contains a pointer to the previous node as well. A **circular linked list** is similar to singly linked list but the last node points to the first node, hence making it circular.


STL lists are implemented using <u>doubly linked lists</u> because of which it we can easily traverse forwards and backward. The only disadvantage of list is that we don't get constant time indexing. This is because it does not use contiguous storage locations.

![Linked lists](https://f879bd6b-a-62cb3a1a-s-sites.googlegroups.com/site/sarvasite/algorithms/fund-algo/linked-list1/Linked-List.GIF?attachauth=ANoY7cqYGQ6Q884kMQ96T6xnk97UnGsTts78kpmPNeMVQVrCYJd8diJQl8lfE3nUr9UqqCv-KaFFr9ZXtNIsHCnHyFJDrDszfUDO_Q8wm4btq2pIvvpsaoQGwfqgtGvJOQrDDaQKGeahS9NkZ0YJIdgeEEPnnzAKXZGj7AVyh_EJQfuyjOUmg6Vkk2wsa9LW_1iPb7H2M1sUvik3lG_kP2ozeZhS1SrwCj4M-dnUpxfIXyWoJNzrz0teVepRr1pZygru5tQmAS0w&attredirects=0)

### Vectors
Vectors are sequence containers representing arrays that can change in size. Just like arrays, we get constant time indexing. 

Compared to arrays vectors use extra memory. When a vector is created it is given a certain size. When the capacity is full, it doubles its storage to accommodate for more elements. This is an expensive ( O(n) ) but since its less often as the size increase, the amortized complexity is O(1).

### Comparison