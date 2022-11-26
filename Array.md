An Array is a collection of items.

Array is a fixed length data structure whereas ArrayList is a variable length Collection class. Since ArrayList can’t be created for primitive data types, members of ArrayList are always references to objects at different memory locations. Therefore in ArrayList, the actual objects are never stored at contiguous locations.

* Array methods:

Arrays.sort: O(n log(n))
`Arrays.sort(intervals, (a, b) -> (a[0] - b[0]));`

Arrays.fill

* ArrayList methods: 

add(), get(), size(), set(), contains(), remove(): O(1)

arraylist.set(int index, E element)
arraylist.add(int index, E element)

toArray()
`list.toArray(new int[list.size()][]);`

![image](https://user-images.githubusercontent.com/57848035/200137505-9b4f9094-9f84-44ea-bc0b-88da4548d2e9.png)
