#  3rd Year Project

![](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/blob/master/screenshot/login.png)

```
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
	<groupId>org.thymeleaf.extras</groupId>
	<artifactId>thymeleaf-extras-springsecurity4</artifactId>	
	<version>2.1.2.RELEASE</version>
</dependency>
```

### [User Guide](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/User-Guide)

### [Technology](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/Technology)

### [Installation & Configuration](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/Installation-&-Configuration)

### [References](https://github.com/alexpt2000gmit/3Year_Project_SpringMVC_Manage_Dashboard/wiki/References)


## Why do we need MVC frameworks?

When we are developing applications in any language, we want to worry about infrastructure as little as possible. This is no different when working with a Web application. Imagine having to deal directly with the HTTP protocol every time we have to develop any functionality. At this point, containers and the Servlets API encapsulate the protocol so we do not have to deal directly with it, but there is still a lot of repetitive work we need to do to develop our logic.

An example of this repetitive work we did was date conversion. Because the HTTP protocol always interprets everything as text, you must transform that date into an object of type Calendar. But whenever we need a date we have the same conversion using SimpleDateFormat.

Another example is that in order to write a Contact object, we need to take the Servlets API parameter by parameter to mount a Contact object by invoking the appropriate setters.

Would not it be much easier for our logic to somehow receive a Contact object already populated with the data that came in the request? Our job would be just for example to invoke the ContactDao passing the Contact to be added.

The big problem is that we are tied to the Servlets API which still requires a lot of manual work to develop our logic. And, just to solve this problem, the MVC frameworks began to appear, in order to reduce the impact of the Servlets API on our work and cause us to worry exclusively about the business logic, which is the code that has Value for the application.

## For this project I will use various technologies, techniques and tools, such as:

* Spring MVC
* Spring Data JPA
* Spring Boot
* Thymeleaf
* Bootstrap
* Design Responsive
* Maven
* MySQL
* Tomcat
* JPA e Hibernate
* Bean Validation
* JQuery
* AJAX
* Spring Tool Suite
* Spring Boot DevTools
