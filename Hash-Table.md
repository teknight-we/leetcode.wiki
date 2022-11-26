Hashtable maps keys to values.

map.containsKey(key)

map.get(key)

map.getOrDefault(key)

map.put(key, value)

map.putIfAbsent(key, value)

if (!map.containsKey(key))
    map.put(key, value);

for (Entry<K,V> entry : map.entrySet())
    entry.getKey() / entry.getValue();

map.keySet(), map.values()

![image](https://user-images.githubusercontent.com/57848035/204075612-0d3296e2-ac47-4fdd-82d3-4b03f1942146.png)
