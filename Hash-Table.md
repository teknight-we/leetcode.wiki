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

![image](https://user-images.githubusercontent.com/57848035/204075689-e57a15c3-aa0e-46ca-be67-4da2757bcdb0.png)
