Deep dive in all used Frameworks

# Build With:

- [Spring Boot](https://spring.io/projects/spring-boot)
- [Spring Security](https://spring.io/projects/spring-security)
- [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [Thymeleaf](https://www.thymeleaf.org/)

## Spring Boot

### What is Spring Boot?

Spring Boot is a **Java web Framework**. 

### How to create a basic Spring Boot project?

1. Go to [https://start.spring.io/](https://start.spring.io/)
2. Load your necessary dependencies
3. Click on generate!

![start_spring](https://user-images.githubusercontent.com/43512582/173677545-a407c70e-b9d0-44d9-890c-c25ec69b7b1f.png)

## Spring Security

### What is Spring Security?

Spring Security is a framework for securing Java-based applications. It provides a comprehensive security solution for Java EE-based enterprise software applications. It includes features for authentication, authorization, and access control, and can be easily integrated with other Spring-based applications. Spring Security is highly customizable and can be used to secure both web-based and non-web-based applications. It is an open-source project that is part of the Spring Framework.

### Microsoft identity platform

To be able to realize the login, we used the Microsoft Identity Platform. With the Microsoft Identity Platform, you can create applications where you can log in with Microsoft identities. In addition, the Microsoft Identity Platform allows me to use the OAuth 2.0 standard.  

#### What is OAuth 2.0?

OAuth 2.0 is an open-standard authorization framework that enables applications to obtain limited access to user accounts on an HTTP service. It allows users to share their private resources (e.g. photos, videos, contact lists) stored on one site with another site without having to hand out their credentials, typically a username and password.

OAuth 2.0 provides a secure way for users to grant third-party access to their resources without sharing their password, and it also provides a way for them to revoke that access. It is often used by social media, cloud storage, and other web-based services to allow users to share their data with third-party applications without giving away their login credentials.

OAuth 2.0 uses a token-based authentication and authorization process, which means that instead of sending a user's login credentials to a server, a unique token is issued that can be used to access protected resources. This token can be passed along with each request to the service, and the service can use it to verify the user's identity and authorize access.

#### Separation between web client and resource server

Since I am following the OAuth 2.0 standard in the project, I decided to implement the resource server as a separate backend. I decided to do this because the separation not only brings more security, but also the development with Pure JavaScript was made possible. 

#### App-Registration

To use the Microsoft login, I first had to register a new app in Microsoft Azure. Since we are still using a resource server, I had to register a second app that acts as an API. After the apps were created, I had to enter the various tokens, passwords and scopes in Spring Boot.



 