# HashMap
```java
Map<Character, Integer> hashmap = new HashMap<>();

hashmap.put(key, val);

hashmap.get(key);
hashmap.getOrDefault(key, default_val);

hashmap.containsKey(key)

hashmap.remove(key);
hashmap.clear();

hashmap.size();
hashmap.isEmpty();
hashmap.clear();


## Loop Through a HashMap

//keys
for (String i : capitalCities.keySet()) {
  System.out.println(i);
}

// values
for (String i : capitalCities.values()) {
  System.out.println(i);
}

```

## Counter
```java
s = "dasgsag";
for (char c : s.toCharArray()) {
    cntr.put(c, cntr.getOrDefault(c, 0) + 1);
}
```