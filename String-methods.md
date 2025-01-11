### iterate through a string
```java
for (char c : s.toCharArray()) {
}
```

### StringBuilder
```java
StringBuilder sb = new StringBuilder();
while (!st.isEmpty()) {
    sb.insert(0, "/" + st.pop());
}

return sb.length() == 0 ? "/" : sb.toString();
```

### equivalent of ''.join(list) in python
```java
String.join("/", st);
```

### charArray to String
```java
char[] tmp = {'a', 'b', 'c'}
String s = new String(tmp);
```