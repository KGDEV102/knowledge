# khi app run thì spring container quét các annotation và gom các bean quản lý 
# RestController -> là đánh dấu bean này là dùng để nhận http request và trả về response dạng json 

#flow req
Client

GET /api/users/1

        |
        ↓

Tomcat Web Server

        |
        ↓

DispatcherServlet

        |
        ↓

HandlerMapping

        |
        ↓

UserController

        |
        ↓

getUser()

7. spring-boot-starter-web đóng vai trò gì?

Dependency này kéo theo:

spring-web
spring-webmvc
jackson
embedded tomcat

Nó cung cấp:

Embedded Tomcat

Để chạy server:

localhost:8080
DispatcherServlet

Nhận request:

HTTP request
      |
      ↓
DispatcherServlet
Spring MVC

Xử lý:

@RequestMapping
@GetMapping
@PostMapping
@PathVariable
@RequestBody

Jackson

Convert:

Java Object
      ↔
JSON
