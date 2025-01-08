### StringBuilder
        StringBuilder sb = new StringBuilder();
        while (!st.isEmpty()) {
            sb.insert(0, "/" + st.pop());
        }

        return sb.length() == 0 ? "/" : sb.toString(); 

### equivalent of ''.join(list) in python
String.join("/", st);