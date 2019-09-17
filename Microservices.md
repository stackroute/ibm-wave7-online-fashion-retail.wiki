## Introduction To Microservices
Microservice architecture is a method of developing software systems. Its focus is building small, reusable, scalable services. Applying Microservices becomes very important when you have to create services for polyglot devices: wearables, Internet of Things (IOT), mobile, desktop, and web. The trend towards providing services for rich, native mobile application and web applications started the trend towards Microservices adoption. This is one reason why microservices lean heavily on web technologies like HTTP/REST/WebSocket with JSON, Message Pack, and their ilk. The web technologies provide a low barrier to entry and least common denominator to communication.

The closest to a standard definition of microservices is Microservices by James Lewis and Martin Fowler.

### Key ingredients to microservices architecture are:

* Independently deployable, small, domain-driven services
* communication through a well-defined wire protocol usually JSON over HTTP (curl-able interfaces)
* Well defined interfaces and minimal functionality
* Avoiding cascading failures and synchronous calls - reactive designing for failure

## Microservices in Online fashion retail

1. user-service
2. login-service
3. designer-service
4. supplier-service
5. manufacturer-service
6. consumer-service
7. reports-service
8. workflow-service
9. recomendations-service

### user-service:
user-service performs the registration functionality. It gets the username, email, password and role of the user(Designer, Supplier, Manufacturer, Consumer). This data is published through kafka and uses mongodb to store the data. End point is "user".

### login-service:
login-service allows only the authenticated users to login. It consumes the data from User-service through kafka and uses Mysql to store the data in database. It also publishes the data through kafka. This service sends a link to the mail specified by the user to reset the password if user forgets the password. End point is "login"
 
### designer-service:
designer-service consumes the data from login-service through kafka. This service can upload designs with the name and image of design. This service selects the supplier material and places order to the supplier and can select the manufacturer to submit the order. This service can view/edit profile of the designer, view previous orders and can logout. It uses mongodb to store the data and publishes the designer order. End point is "designs" and "designer".

### supplier-service:
supplier-service gets the orders from the designer-service and can accept/reject the order from the designer. The designer gets notified about acceptance or rejection of the order.This service allows supplier to add the materials available. This service can view/edit profile of the supplier, view previous orders and can logout. supplier-service consumes the data from login-service and publishes through kafka. It uses mongodb to store the data. End points are "supplier" and "material".

### manufacturer-service:
manufacturer-service gets the orders from the designer-service and can accept/reject the order from the designer. The designer gets notified about acceptance or rejection of the order.This service allows the manufacturer to add the base prices for the product that he/she manufacturers. This service can view/edit profile of the manufacturer, view previous orders and can logout. manufacturer-service consumes the data from login-service and also publishes through kafka. It uses mongodb to store the data. End points are "manufacturer" and "baseprice".

### consumer-service:
consumer-service can view the end products and can add the product to the cart. The product can also be deleted from the cart. This service can view/edit profile of the consumer, view previous orders and can logout. consumer-service consumes the data from Login-service and publishes through kafka. It uses mongodb to store the data. End points are "consumer" and "product".

### reports-service:
reports-service consumes the data from user-service, designer-service, consumer-service through kafka. This service provides the data about the number of designers, suppliers, manufacturers registered, number of designs uploaded by the designers, number of products got sold. It uses mongodb to store the data. End point is "reports"

### recomendations-service:
recomendations-service consumes the data from designer-service, supplier-service, manufacturer-service, consumer-service through kafka. This service gives recomendations to the designer-service about suppliers, manufacturers and consumer-service.  It uses mongodb to store the data.


