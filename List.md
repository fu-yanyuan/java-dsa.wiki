# ArrayList

### basic
```java
ArrayList<Integer> lst = new ArrayList<>();

// add item
lst.add(1);
lst.add(3);
lst.add(5);
// access
lst.get(2) // return 5
// change
lst.set(2, 4); // [1, 3, 4]
// size
lst.size();

lst.remove(index);
lst.clear();
```

### Loop
```java
for (int num : lst) {}

for (int i=0; i<lst.size(); i++) {
    lst.get(i);
}
```

### sort
```java
ArrayList<String> lst2 = new ArrayList<>();
lst2.add("ccc");
lst2.add("bbb");
lst2.add("ccc");
Collections.sort(lst2);

Collections.sort(lst2, new Comparator<String>() {
    @Override
    public int compare(String s1, String s2) {
        return s2.compareTo(s1); // reverse order 
    }
}

```