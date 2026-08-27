Cách cơ bản nhất:

String name = "Kiet";
int age = 22;


String s = "Name: " + name + ", age: " + age;

Cách formatted():

String s = "Name: %s, age: %d".formatted(name, age);

hoặc:

String s = String.format("Name: %s, age: %d", name, age);

Java dùng các format specifier như %s, %d, %f... cho String.format/formatted.

Còn {} mà bạn thường thấy:

log.info("User {} logged in", username);v