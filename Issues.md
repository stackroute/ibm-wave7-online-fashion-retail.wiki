# Issues

## Issue 
* Context: Docker compose
* Issue Description: In Eureka server, unable to register login, manufacturer, supplier microservices . 
* Solution: Added required dependencies and annotations.

## Issue 
* Context: Login-service
* Issue Description: Unable to authenticate username and password
* Solution: Replaced permitAny to permitAll in WebSecurityConfig

## Issue 
* Context: UI responsiveness
* Issue Description: Unable to get responsive UI
* Solution: Making the header and footer responsive

## Issue 
* Context: Kafka
* issue Description: Cannot consume data from other microservice through kafka
* Solution: Adding different groupIds for different microservices

## Issue 
* Context: Errors in Login-service
* issue Description: Missing Hibernate.dialect.MYSQL5Dialect
* Solution: Added hibernate properties in properties

## Issue 
* Context: Exceptions
* issue Description: Exceptions in supplier-service microservice as ClassNotFoundException, 
  BeanDefinatonNotFoundException
* Solution: Added Jackson dependency

## Issue 
* Context: Errors during running the application
* issue Description: login-service has id as String in POJO but it is Integer in repository 
* Solution: Two ids are made in login-service JWT token requires integer id and id which is consumed from the user-service is String

## Issue 
* Context: supplier-service
* issue Description: Unable to run the tomcat in supplier-service
* Solution: Added scope as provided to the tomcat dependency

