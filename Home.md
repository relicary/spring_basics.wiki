# Spring & Sping Boot
This project follows the lessons given by Madan Reddy from [eazybytes](https://github.com/eazybytes) in its course [Master Spring 6, Spring Boot 3, REST, JPA, Hibernate](https://www.udemy.com/course/spring-springboot-jpa-hibernate-zero-to-master/)

## What is Spring?
* It is a framework focused on building web applications in Java.
* Mature, prowerful & highly flexible.
* Focused on speed, simplicity and productivity

**NOTE:** Jakarta is the Java maintained by the community

## Jakarta EE vs Spring
Java EE 8 (2017) → Jakarta EE 8 (2019)

* Java/Jakarta EE contains Servlets, JSP, EJB, JMS, RMI, JPA, JSF, JAXB, JAX-WS, Web Sockets
* Spring makes easier these contents for Web App Development

## Spring Core
It is the heart of the framework and it is related with near 50 projects which cover each scenario of Web Development.

**Which contains?**

* [Inversion of Control](https://github.com/relicary/spring_basics/wiki/Home/_edit#inversion-of-control-ioc)
* Dependency Injection
* Beans
* Context
* Spring Expression Language
* Inversion of Control Container

### Inversion of Control (IoC)

* It is a SW Design Principle.
* Instead leave the developer controls the the flow of an app, this work is done by the FW.
* The ammount of code is reduced

### Dependency Injection (DI)

* It is the pattern used to achieve the IoC reducing the coupling between multiple objects.
* The Unit Testing is easier to implement.
* More maintanability
* More reusability
* Allows concurrent implementation
* Replacing modules has no side effects on other modules.

### Beans

* It is a class instantiated by Spring

### Context

* It is the space which contains the instances than the framework manages

### Spring Expression Language

* It is an expression language for quering and manipulating objects

### Inversion of Control Container
It is responsible of the whole Beans Lifecycle

* Instantiate the Application class
* Configure the objects
* Assembling the dependencies between objects

The two types are:

* BeanFactory
* ApplicationContext

Given the Application Classes and Configuration Instructions, Spring Application Context creates a fully App instance ready for using.