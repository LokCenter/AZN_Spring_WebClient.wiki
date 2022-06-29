# Overview

![172540708-1850fb08-f4c7-485d-a33c-5a96923317a2](https://user-images.githubusercontent.com/43512582/173890432-fc6f3fa5-0a06-477f-b1ec-f4809b926312.png)

# Tables

## Role

Roles are used by Spring Security.

### Roles

- ROLE_ADMIN
- ROLE_USER

### Role Model in Java

<img width="373" alt="Screen Shot 2022-06-15 at 7 47 01 PM" src="https://user-images.githubusercontent.com/43512582/173892041-716180aa-66aa-4fda-b622-5ce7236f2844.png">

[Role Class (Role.java)](https://github.com/LokCenter/AZN_Spring_ResourceServer/tree/main/src/main/java/com/lokcenter/AZN_Spring_ResourceServer/database/Role.java)

## Privilege

Privileges are used by Spring Security. 

### Privileges

- READ_PRIVILEGE
- WRITE_PRIVILEGE

### Privilege Model in Java 
<img width="289" alt="Screen Shot 2022-06-15 at 7 56 18 PM" src="https://user-images.githubusercontent.com/43512582/173893640-53a747db-c61e-41bc-a854-db40b2d21bea.png">

[Privilege Class (Privilege.java)](https://github.com/LokCenter/AZN_Spring_ResourceServer/tree/main/src/main/java/com/lokcenter/AZN_Spring_ResourceServer/database/Privilege.java)

## ROLE_Privileges

This table is used to assign privileges to roles. 

**NOTE: This table has no separate class like role and privileges.**

### Generate table

To generate a table from 2 Java Classes, use `@ManyToMany`. 

<img width="685" alt="Screen Shot 2022-06-16 at 6 43 34 PM" src="https://user-images.githubusercontent.com/43512582/174123199-c9ac1af8-59f4-4e74-a306-ef98cdf7294d.png">

[Role Class (Role.java)](https://github.com/LokCenter/AZN_Spring_ResourceServer/tree/main/src/main/java/com/lokcenter/AZN_Spring_ResourceServer/database/Role.java)

## User

This table is used for Login in Spring Security and to store some account details.

### User Model in Java 

<img width="291" alt="Screen Shot 2022-06-16 at 6 56 27 PM" src="https://user-images.githubusercontent.com/43512582/174125411-ad6bbbb4-2585-486b-bcbd-870553986b73.png">

[User Class (User.java)](https://github.com/LokCenter/AZN_Spring_ResourceServer/tree/main/src/main/java/com/lokcenter/AZN_Spring_ResourceServer/database/User.java)

## User_Roles

This table is used to assign roles to users. 

### Generate table

<img width="639" alt="Screen Shot 2022-06-16 at 7 03 15 PM" src="https://user-images.githubusercontent.com/43512582/174126544-b9f381d7-2b8e-4d2a-a3b5-fb3d7d15920e.png">

[User Class (User.java)](https://github.com/LokCenter/AZN_Spring_ResourceServer/tree/main/src/main/java/com/lokcenter/AZN_Spring_ResourceServer/database/User.java)