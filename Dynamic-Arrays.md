
### Arrays
Arrays are data structures that help store multiple values of same data type in a single variable. The disadvantages are:
* The size of the array has to be given in advanced.
* It is not possible to remove and insert elements in the array.

To overcome these difficulties with a statistically allocated arrays, we use dynamic arrays. The STL has two implementations of dynamic arrays:
* List.
* Vectors

### Lists
Lists are implemented using a sequence of structures called nodes which contain data and a pointer to the next node. Such a list is called **singly linked list**. Each list has a head which is the first node in the list. The last node does not point to anything. In **doubly linked list**, the node contains a pointer to the previous node as well. A **circular linked list** is similar to singly linked list but the last node points to the first node, hence making it circular.

![Linked lists](https://f879bd6b-a-62cb3a1a-s-sites.googlegroups.com/site/sarvasite/algorithms/fund-algo/linked-list1/Linked-List.GIF?attachauth=ANoY7cqYGQ6Q884kMQ96T6xnk97UnGsTts78kpmPNeMVQVrCYJd8diJQl8lfE3nUr9UqqCv-KaFFr9ZXtNIsHCnHyFJDrDszfUDO_Q8wm4btq2pIvvpsaoQGwfqgtGvJOQrDDaQKGeahS9NkZ0YJIdgeEEPnnzAKXZGj7AVyh_EJQfuyjOUmg6Vkk2wsa9LW_1iPb7H2M1sUvik3lG_kP2ozeZhS1SrwCj4M-dnUpxfIXyWoJNzrz0teVepRr1pZygru5tQmAS0w&attredirects=0)

### Vectors


### Comparison