Java Data Structure wiki!


## Stack
```java
Stack<String> stack = new Stack<String>();

//Pushes an item onto the top of this stack.
stack.push();

//Removes the object at the top of this stack and returns that object as the value of this function.
stack.pop();

//Looks at the object at the top of this stack without removing it from the stack.
stack.peek();

//Tests if this stack is empty.
stack.empty();

stack.search(Object o);
```

## HashMap
```java
HashMap<Character, Integer> hashmap = new HashMap<>();

hashmap.put(key, val);

hashmap.get(key);

hashmap.remove(key);
hashmap.clear();

hashmap.size();

//Loop Through a HashMap

//keys
for (String i : capitalCities.keySet()) {
  System.out.println(i);
}

// values
for (String i : capitalCities.values()) {
  System.out.println(i);
}

```