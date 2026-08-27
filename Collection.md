| Collection      |       add / put |  contains / get | Có thứ tự?            |
| --------------- | --------------: | --------------: | --------------------- |
| `HashMap`       | O(1) trung bình | O(1) trung bình | ❌                     |
| `HashSet`       | O(1) trung bình | O(1) trung bình | ❌                     |
| `TreeMap`       |        O(log n) |        O(log n) | ✅ sorted theo key     |
| `TreeSet`       |        O(log n) |        O(log n) | ✅ sorted              |
| `LinkedHashMap` |         O(1) TB |         O(1) TB | ✅ giữ insertion order |
| `LinkedHashSet` |         O(1) TB |         O(1) TB | ✅ giữ insertion order |

# More function in Set: 
treeSet.first();
treeSet.last();

treeSet.floor(x);    // <= x gần nhất
treeSet.ceiling(x);  // >= x gần nhất

treeSet.lower(x);    // < x gần nhất
treeSet.higher(x);   // > x gần nhất


# Map: 
| Method              | Dùng khi nào                             | Mức độ nên nhớ |
| ------------------- | ---------------------------------------- | -------------- |
| `getOrDefault()`    | lấy value, nếu chưa có thì dùng mặc định | ⭐⭐⭐⭐⭐          |
| `putIfAbsent()`     | chỉ thêm nếu key chưa tồn tại            | ⭐⭐⭐⭐           |
| `computeIfAbsent()` | nếu chưa có thì tạo value                | ⭐⭐⭐⭐⭐          |
| `merge()`           | cộng/gộp value cũ với value mới          | ⭐⭐⭐⭐⭐          |

# HashMap and HashSet override equals and hash method 
-> override when custom object and want jvm look 2 object which has the same value is the one object 

- JVM don't know 2 object with the same value is one -> therefore we have to override hash and equal method 
# String, Integer, Long,... -> java override automatically 

```java
class User {

    private int id;
    private String name;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof User user)) return false;

        return id == user.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}

hash or equal with one field we want 
```