Welcome to the ProductRegistrationTemplate wiki!

Product Technologies
1. Spring Boot
2. Java 17
3. Slf4j
4. Thymeleaf

Product Details
1. Server Port : 8080
2. This application is a template for https://github.com/nabdrazak/ProductRegistration

Functional Testing
1) Test Product using Postman
2) Test Product using Web Browser
3) Main URL at Postman
    http://localhost:8080/template/products/
4) Main URL at Web Browser
    http://localhost:8080/home/
5) Available Functions at Postman
    > [GET]
    > [GET BY ID]
    > [POST]
    > [PUT]
    > [DELETE]
6) Available Functions at Web Browser
    > [GET]
    > [GET BY ID]
    > [POST]
    > [PUT]
    > [DELETE]

Type Of Exceptions
1) From Postman
    > [Product Not Found Exception]
    > [Duplicate ID Exception]
2) From Web Browser
    > [Duplicate ID Exception]

Function Details at Postman
1. GET Url : http://localhost:8080/template/products/
2. GET BY ID Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception
3. POST Url : http://localhost:8080/template/products/ Available Exceptions * Duplicate Id Exception
4. PUT Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception
5. DELETE Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception

Function Details at Web Browser
1. http://localhost:8080/home/
    * Index page
2. http://localhost:8080/home/list-products
    * List Product
3. http://localhost:8080/home/save-product
    *  Add Product
4. http://localhost:8080/home/delete-product/{id}
    *  Delete Product
5. http://localhost:8080/home/update-product/{id}
    *  Update Product

Sample Data For Some Functions With Postman
1. Post `{"products":[{"id":"9","name":"Sticky Bean"},{"id":"10","name":"PineApples"}]}`
2. Put `{  "name":"Dragon Fruit" }`

Sample Data For Some Functions With Web Browser
1. ![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/8a66227a-b5ea-483d-881b-c13e4cdbeb02)

Test Functions With Postman
1. POST
2. POST [DUPLICATE ID]
3. GET
4. GET BY ID
5. GET BY ID [Product Not Found]
6. PUT [Successfully Update Product]
7. PUT [Product Not Found]
8. DELETE [Successfully Delete Product]
9. DELETE [Product Not Found]