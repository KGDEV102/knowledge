Parent p = new Child();

Có 2 kiểu:

Parent p = new Child();
^^^^^^      ^^^^^
reference  object thật
type       type
Reference type: kiểu của biến p → Parent
Object type: object thật trong memory → Child

# Method override: con override method cha, không static 
-> khi gọi hàm thì chạy của con 
# Method hidding: class con khai báo static method giống class cha, chỉ xảy ra với static method, không có override, 
```java
class Parent {
    static void hello() {
        System.out.println("Parent");
    }
}

class Child extends Parent {
    static void hello() {
        System.out.println("Child");
    }
}

Parent p = new Child();

p.hello();
```
-> chạy parrent 
