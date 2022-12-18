An Array is a collection of items.

Array is a fixed length data structure whereas ArrayList is a variable length Collection class. 

An array can contain both primitive data types as well as objects of a class depending on the definition of the array. However, ArrayList only supports object entries, not the primitive data types.

Since ArrayList can’t be created for primitive data types, members of ArrayList are always references to objects at different memory locations. Therefore in ArrayList, the actual objects are never stored at contiguous locations. References of the actual objects are stored at contiguous locations. 

On the other hand, in the array, it depends whether the array is of primitive type or object type. In the case of primitive types, actual values are contiguous locations, but in the case of objects, allocation is similar to ArrayList.

* Array methods:

Arrays.sort: O(n log(n))
`Arrays.sort(intervals, (a, b) -> (a[0] - b[0]));`

Arrays.fill

Arrays.copyOf(array, array.length); produces a shallow copy

* ArrayList methods: 

add(), get(), size(), set(), contains(), remove(): O(1)

arraylist.set(int index, E element)
arraylist.add(int index, E element)

toArray()
`list.toArray(new int[list.size()][]);`

![image](https://user-images.githubusercontent.com/57848035/200137505-9b4f9094-9f84-44ea-bc0b-88da4548d2e9.png)
