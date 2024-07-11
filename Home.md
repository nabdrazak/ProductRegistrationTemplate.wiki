# Welcome to the ProductRegistrationTemplate wiki!

## Code URL
https://github.com/nabdrazak/ProductRegistrationTemplate

## Main Service
https://github.com/nabdrazak/ProductRegistration/wiki

## Product Technologies
1. Spring Boot
2. Java 17
3. Slf4j
4. Thymeleaf

## Product Details
1. Server Port : 8080
2. This application is a template for https://github.com/nabdrazak/ProductRegistration

## Functional Testing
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

## Type Of Exceptions
1) At Postman
    > [Product Not Found Exception]
    > [Duplicate ID Exception]
2) At Web Browser
    > [Duplicate ID Exception]

## URL Details at Postman
1. GET Url : http://localhost:8080/template/products/
2. GET BY ID Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception
3. POST Url : http://localhost:8080/template/products/ Available Exceptions * Duplicate Id Exception
4. PUT Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception
5. DELETE Url : http://localhost:8080/template/products/9 Available Exceptions * Product Not Found Exception

## Function Details at Web Browser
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

## Sample Data For Some Functions With Postman
1. Post `{"products":[{"id":"9","name":"Sticky Bean"},{"id":"10","name":"PineApples"}]}`
2. Put `{  "name":"Dragon Fruit" }`

## Sample Data For Some Functions With Web Browser
1. ![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/8a66227a-b5ea-483d-881b-c13e4cdbeb02)

## Test Functions With Postman
1. POST
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/777a292e-ba44-431e-af08-c224bd82c083)
2. POST [DUPLICATE ID]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/2952af8c-ecbb-4f01-bcb3-b6c8955754ea)
3. GET
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/313bce6c-874d-4b03-a7d2-105889bad7aa)
4. GET BY ID
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/907cbf82-3ef9-4de5-a04f-ebd35d410e9e)
5. GET BY ID [Product Not Found]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/19341508-912f-4e57-bac9-13ae6d8fe39b)
6. PUT [Successfully Update Product]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/f97a0650-9015-4ef9-bf46-df7bea7403b1)
7. PUT [Product Not Found]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/755f7df3-10d3-47c1-a8b6-4e046fbffa1e)
8. DELETE [Successfully Delete Product]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/8cd9596a-707a-4bb9-99b6-f982efc3c508)
9. DELETE [Product Not Found]
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/ce5efe9e-834f-4e01-863c-a081c40a2b6c)

## Test Functions With WEB Application
1. Index page
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/f703188f-f435-4dc7-9ab4-382b0c1f6381)
2. List Products
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/420c9c0a-5fac-4885-bc4c-c9dd0e8faed5)
3. Add Product
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/8066aeb0-5c0d-47b1-be42-609f6efbce18)
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/2a9fd827-7dd9-4035-ac82-fac66c71be4b)
4. Update Product
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/18b07c62-6805-4af3-9023-2e2b11eb0fb0)
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/57848e83-1b92-4f36-b35c-dd14787edd65)
5. Delete Product
![image](https://github.com/nabdrazak/ProductRegistrationTemplate/assets/13074850/5dba4e5d-8d48-4eeb-846b-960f173b2197)
