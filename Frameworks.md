# Contents

1. [Java Frameworks](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#Java-Frameworks)
    1. [Build With](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#Build-With)
    1. [Spring Boot](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#Spring-Boot)
        - [What is Spring Boot?](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#what-is-spring-boot)
        - [How to create a basic Spring Boot project?](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#how-to-create-a-basic-spring-boot-project)
    1. [Spring Security](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#Spring-Security)
        - [What is Spring Security?](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#what-is-spring-security)
        - [Roles](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#roles)
        - [Microsoft identity platform](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#microsoft-identity-platform)
    1. [Thymeleaf](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#thymeleaf)
        - [What is Thymeleaf?](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#what-is-thymeleaf)
        - [How to use Thymeleaf?](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#how-to-use-thymeleaf)
        - [Access Thymeleaf data with JavaScript](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#access-thymeleaf-data-with-javascript)
1. [JavaScript Frameworks](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#JavaScript-Frameworks)
    1. [Axios](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#axios)
    1. [MomentJS](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#momentjs)
    1. [jQuery](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#jquery)
    1. [Daypilot](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#daypilot)
1. [Test Frameworks](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#Test-Frameworks)
    1. [JUnit5](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#junit5)
    1. [Selenium](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#selenium)
    1. [Recommended](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Frameworks#recommended)

## Java Frameworks


### Build With:

* [Spring Boot](https://spring.io/projects/spring-boot)
* [Spring Security](https://spring.io/projects/spring-security)
* [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
* [Thymeleaf](https://www.thymeleaf.org/)

### Spring Boot

#### What is Spring Boot?

Spring Boot is a **Java web Framework**.

#### How to create a basic Spring Boot project?

1. Go to [https://start.spring.io/](https://start.spring.io/)
2. Load your necessary dependencies
3. Click on generate!

![start_spring](https://user-images.githubusercontent.com/43512582/173677545-a407c70e-b9d0-44d9-890c-c25ec69b7b1f.png)

### Spring Security

#### What is Spring Security?

Spring Security is a framework for securing Java-based applications. It provides a comprehensive security solution for Java EE-based enterprise software applications. It includes features for authentication, authorization, and access control, and can be easily integrated with other Spring-based applications. Spring Security is highly customizable and can be used to secure both web-based and non-web-based applications. It is an open-source project that is part of the Spring Framework.

#### Roles

In Spring Security, roles are used to define the level of access that a user has to different parts of the application. Roles are typically defined as strings, such as "ADMIN", "USER", etc. Users can be assigned one or more roles, which determine what actions they are allowed to perform within the application.

For example, an "ADMIN" role might have access to all parts of the application, while a "USER" role might only have access to a subset of the application's features. The specific roles and permissions can be configured in the application's security configuration.

#### Microsoft identity platform

To be able to realize the login, we used the Microsoft Identity Platform. With the Microsoft Identity Platform, you can create applications where you can log in with Microsoft identities. In addition, the Microsoft Identity Platform allows me to use the OAuth 2.0 standard.  

##### What is OAuth 2.0?

OAuth 2.0 is an open-standard authorization framework that enables applications to obtain limited access to user accounts on an HTTP service. It allows users to share their private resources (e.g. photos, videos, contact lists) stored on one site with another site without having to hand out their credentials, typically a username and password.

OAuth 2.0 provides a secure way for users to grant third-party access to their resources without sharing their password, and it also provides a way for them to revoke that access. It is often used by social media, cloud storage, and other web-based services to allow users to share their data with third-party applications without giving away their login credentials.

OAuth 2.0 uses a token-based authentication and authorization process, which means that instead of sending a user's login credentials to a server, a unique token is issued that can be used to access protected resources. This token can be passed along with each request to the service, and the service can use it to verify the user's identity and authorize access.

##### Separation between web client and resource server

Since I am following the OAuth 2.0 standard in the project, I decided to implement the resource server as a separate backend. I decided to do this because the separation not only brings more security, but also the development with Pure JavaScript was made possible.

##### App-Registration

To use the Microsoft login, I first had to register a new app in Microsoft Azure. Since we are still using a resource server, I had to register a second app that acts as an API. After the apps were created, I had to enter the various tokens, passwords and scopes in Spring Boot.

To create a new application in Microsoft Azure, you can follow these steps:

1. Log in to the Azure portal and navigate to the Azure Active Directory blade.

2. Select the App registrations option from the left-hand menu.

3. Click the + New registration button to create a new application.

4. Enter a name for the application and select the appropriate supported account types (such as 'Accounts in this organizational directory only' or 'Accounts in any organizational directory').

5. In the Redirect URI section, choose the type of application you're building, and configure the redirect URI accordingly.

6. Click the Register button to create the application.

7. Once the application is created, you can navigate to its settings by selecting it from the list of app registrations.

8. In the settings page, you can configure various aspects of the application, such as authentication, API permissions, and more.

9. You can also create a new client secret and a new client ID which will be used for authentication by the application.

10. To grant the application access to resources and services, you can go to the API permissions section, select the desired API, and assign the necessary permissions to the application.

**Default Apps** 

* user-api: This backend application is responsible for OAuth 2.0 functionality.
* userwebapp-ssl: This frontend application is used to create a user login interface, and it requires SSL encryption.
* userwebapp: This frontend application is responsible for creating a user login interface, and SSL encryption is necessary for its operation.

**Permissions - userwebapp-ssl**

![image](https://github.com/LokCenter/AZN_Spring_WebClient/assets/43512582/8186b7ae-2726-4350-9f86-b3e20f07dad6)


##### Marry Spring Security with Azure

In order to use the Microsoft login, the login had to be redirected to Microsoft. To make this possible, the Spring security configuration had to be extended with the Microsoft implementations. To do this, I had to create a `SecurityConfiguration` class that points to Microsoft when logging in.

##### Using Microsoft Roles in Spring

To set certain rules in the web app e.g., who has access to the admin page, I use roles e.g., admin and user. This way, I have multiple roles set at app registration. By default, the roles are sent with each login in the token, but the tokens have the roles in the wrong place, so Spring Boot does not recognize them as such. Therefore, I had to rewrite the OAuth2UserService in the `SecurityConfiguration` class so that the roles are correct again.

##### Logout

To logout I had to set in `SecurityConfiguration` class how Spring Security gets to the Microsoft logout, for this I had to set `oidcLogoutSuccessHandler` from Microsoft, for this the session was set as invalid and all cookies and tokens were deleted from the user.  If the logout was successful, the user can simply log in again via the page.

##### Connect web client with resource server

To be able to send requests to the resource server, I use the Spring WebClient. The WebClient is an interface that is the main entry point for making web requests. Since we are using OAuth 2.0 in the project, the WebClient must also work with it, so I have set `WebClientConfiguration` class which URL the resource server has, in addition I have rewritten the WebClient so that it can send and accept OAuth 2.0 requests.
So that the resource server can act as a resource server, I had to extend in the `SecurityConfiguration` as `AadResourceServerWebSecurityConfigurerAdapter`.

### Thymeleaf

#### What is Thymeleaf?

Thymeleaf is a Java-based template engine that is used to create dynamic web pages, it is designed to work seamlessly with the Spring Framework and other web development frameworks. It allows developers to create HTML, XML, or other markup templates using natural template syntax, which is very similar to the structure of the target document. It also provides a set of features to help with template processing, such as template caching, internationalization, and more.

#### How to use Thymeleaf

1. Create a template file called `index.html` in the `src/main/resources/templates` folder. This file will be used to create the web page. Here's an example of what the file might look like:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Welcome</title>
</head>
<body>
    <h1>Hello, {{name}}!</h1>
</body>
</html>
```

2. Create a controller class called `MyController.java` and use the `@Controller` annotation to mark it as a controller. In this class, you can define a method to handle a specific request and return the template file created in step 2. Here's an example of what the class might look like:

```java
@Controller
public class MyController {
    @GetMapping("/")
    public String index(Model model) {
        model.addAttribute("name", "Christian Lehnert");
        return "index";
    }
}
```

3. Start the application and visit `http://localhost:8880` in your web browser. You should see the message "Hello, Christian Lehnert!" displayed on the page.

### Access Thymeleaf data with JavaScript.

```html
<script th:inline="javascript">
            /*<![CDATA[*/
            let data = /*[[${data}]]*/ null;

            /*]]>*/
</script>
```


## JavaScript Frameworks

### Axios
[Axios](https://axios-http.com/docs/intro) is a popular JavaScript library that provides a simple and efficient way to make HTTP requests from a web browser. It is commonly used in modern web development for performing AJAX (Asynchronous JavaScript and XML) requests, which allows for updating parts of a web page without requiring a full page refresh.

Axios is built around a Promise-based API, which makes it easy to handle asynchronous requests and manage responses in a clean and concise manner. When making a request with Axios, you can use the .then() method to handle the response or the .catch() method to handle errors.

##### Example:

```javascript
axios.get('https://jsonplaceholder.typicode.com/posts/1')
  .then(function (response) {
    // handle success
    console.log(response.data);
  })
  .catch(function (error) {
    // handle error
    console.log(error);
  });
```
In this example, the .then() method is used to handle the success case, and any errors that occur during the request will be caught by the .catch() method at the end of the chain.

### MomentJS

[MomentJS](https://momentjs.com/) is a JavaScript library that provides a simple and efficient way to work with dates and times in JavaScript. It offers a variety of methods for parsing, validating, manipulating, and formatting dates and times in a consistent and easy-to-use API. MomentJS can simplify and streamline your JavaScript code when working with dates and times, and help you avoid common pitfalls and edge cases that can arise when working with these types of data.

### jQuery

[jQuery](https://jquery.com/) is a fast, small, and feature-rich JavaScript library designed to simplify client-side scripting of HTML. jQuery simplifies the process of manipulating HTML documents, handling events, animating elements, and communicating with a server.

### Daypilot
[DayPilot Lite](https://javascript.daypilot.org/open-source/) is a free and open-source version of DayPilot - a library of calendar/scheduler UI components. It can help you build calendar, scheduling, project management and resource booking applications.

#### Information
* Version: 2022.2.384-lite
* License: [Apache Software License 2.0](http://www.apache.org/licenses/LICENSE-2.0)

#### Changes:
* Added the functionality to change the barcolor on events displayed in the calendar.
* Changed the cell height.
* Adjusted the appearance of the modal (not in use because creating another modal from the ground up fit the project's needs better).
* Adjusted the header colors.
* Changed the background color of the calendar cells to differentiate between weekdays and weekend.
* Added a class which changes the background color of cells.

## Test Frameworks

### JUnit5

[JUnit5](https://junit.org/junit5/docs/current/user-guide/) is the latest version of the popular Java testing framework, JUnit. It provides a simple and powerful way to write and execute automated tests for Java applications.

JUnit solves the problem of ensuring that the code written by developers is correct and performs as expected. With JUnit, developers can write test cases for their code, which are automatically executed every time they make changes, allowing them to quickly detect and fix issues before they become bigger problems. JUnit also provides a way to measure code coverage, which helps developers ensure that all parts of their code have been tested. This leads to a more robust, maintainable, and reliable codebase, which is essential for delivering high-quality software applications.

### Selenium

[Selenium](https://www.selenium.dev/) was integrated into the project. However, this happended too late, so that it no longer has any use for the project at this point.

### Recommended

If the project is extended, it is recommended to write tests as early as possible (see Test-Driven-Development).

#### jsoup

[jsoup](https://jsoup.org/) is an alternative for Selenium and for some cases it is advised to use it instead of selenium.

<p align="right">(<a href="#top">back to top</a>)</p>