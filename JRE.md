JRE (Java Runtime Environment)
│
├── JVM
│   ├── Class Loader
│   ├── Runtime Memory Areas
│   ├── Execution Engine
│   │   ├── Interpreter
│   │   ├── JIT Compiler
│   │   └── Garbage Collector
│   └── JNI / Native support
│
└── Java Runtime Libraries
    ├── java.lang
    ├── java.util
    ├── java.io
    ├── java.net
    └── ...

- class loader: load .class file and upload them into JVM 
- Memory areas: provide runtime memory: stack, heap, 
- interpreter: read and execute bytecode
- JIT compiler: - compiler bytecode -> machine code -> CPU 

# khi run app: 
.java
 │
 │ javac
 ↓
.class
 │
 │ package
 ↓
application.jar

sau đó: 
java -jar application.jar
JVM khởi động
    ↓
Class Loader load .class
    ↓
JVM cấp Runtime Memory
    ↓
Execution Engine chạy bytecode
    ↓
JIT tối ưu code chạy nhiều
    ↓
GC quản lý object trên Heap