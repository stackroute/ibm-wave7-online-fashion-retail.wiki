## Introduction To Microservices
Microservice architecture is a method of developing software systems. Its focus is building small, reusable, scalable services. Applying Microservices becomes very important when you have to create services for polyglot devices: wearables, Internet of Things (IOT), mobile, desktop, and web. The trend towards providing services for rich, native mobile application and web applications started the trend towards Microservices adoption. This is one reason why microservices lean heavily on web technologies like HTTP/REST/WebSocket with JSON, Message Pack, and their ilk. The web technologies provide a low barrier to entry and least common denominator to communication.

The closest to a standard definition of microservices is Microservices by James Lewis and Martin Fowler.

### Key ingredients to microservices architecture are:

* Independently deployable, small, domain-driven services
* communication through a well-defined wire protocol usually JSON over HTTP (curl-able interfaces)
* Well defined interfaces and minimal functionality
* Avoiding cascading failures and synchronous calls - reactive designing for failure