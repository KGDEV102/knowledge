- Dùng comperable hoặc comparator để hỗ trợ cho việc sắp xếp 
- Với Integer, String java biết sẵn -> mặc định tăng dần 
- Nhưng với class custom như 
```java
class User {
    String name;
    int age;
}
không biết sort thế nào
```
# Comparable là interface có chứa hàm compareTo 
```java
class User implements Comparable<User>{

    String name;
    int age;


    @Override
    public int compareTo(User other){

        return Integer.compare(this.age, other.age);
    }
}
```
âm thì tăng dần, còn dương thì giảm dần, 0 thì hiện tại đứng trước 

# Comparator: quyết định việc so sánh khi sort bên ngoài 
## tăng dần 
users.sort(
    Comparator.comparing(User::getAge)
);
## giảm dần 
users.sort(
    Comparator.comparing(User::getAge)
              .reversed()
);
# Thực tế thường dùng Comparator hơn: 
@GetMapping("/users")
public List<UserDTO> getUsers(){

    return users.stream()
        .sorted(
          Comparator.comparing(UserDTO::getCreatedAt)
                    .reversed()
        )
        .toList();
}

