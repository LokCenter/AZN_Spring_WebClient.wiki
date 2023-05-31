# Contents

1. [Memcached](#memcached)
   1. [How we used Memcached in our project](#how-we-used-memcached-in-our-project)
1. [PostgreSQL](#postgresql)
    1. [What problem does PostgreSQL solve?](#what-problem-does-postgressql-solve)
    1. [hstore](#hstore)
    1. [Data Modeling](#data-modeling)
        1. [defaults](#defaults)
        1. [general_vacation](#general_vacation)
        1. [user_info](#user_info)
        1. [users](#users)
        1. [month_plan](#month_plan)
        1. [requests](#requests)
        1. [work_time](#work_time)
        1. [day_plan_data](#day_plan_data)
        1. [balance](#balance)
        1. [messages](#messages)
1. [Important information](#important-information)

## Memcached

[Memcached](https://memcached.org/) is a high-performance, distributed caching system that is used to speed up dynamic web applications by reducing the number of times data needs to be fetched from a database or other storage system. It is now widely used by many large websites, including Facebook, Wikipedia, and Twitter.

Memcached is designed to store key-value pairs in memory, making data retrieval fast and efficient. It is often used to cache data that is expensive to compute or fetch from a database, such as user authentication data, session data, or frequently accessed data. By storing this data in memory, it can be accessed much faster than if it were stored on disk, reducing the load on the backend database or storage system and improving the overall performance of the application.

Memcached is a distributed system, which means that it can be scaled horizontally to handle large volumes of data and requests. It operates in a client-server architecture, where one or more client applications communicate with one or more Memcached servers to retrieve and store data. This allows the system to be highly available, fault-tolerant, and scalable, with multiple servers sharing the load and providing redundancy in case of server failure.

### How we used Memcached in our project

We use Memcached to cache not finished DayPlanData objects to reduce Database read/writes. Each item is cached for only 24 hours. 

## PostgreSQL

[PostgreSQL](https://www.postgresql.org/) is an open-source, object-relational database management system that uses and extends the SQL language. It is known for its reliability, robustness, and adherence to SQL standards, and is used by many large organizations, particularly in the scientific and academic communities. PostgreSQL can handle a wide variety of data types and supports complex queries and data analysis.

### What Problem Does PostgresSQL Solve?

PostgreSQL solves the problem of managing and storing large amounts of structured and unstructured data in a way that is efficient, reliable, and scalable. It provides a way to organize, retrieve, and manipulate data in a way that can be easily queried and analyzed. It is particularly useful for applications that require a high degree of data integrity and consistency, such as financial systems, e-commerce websites, and scientific research databases. PostgreSQL also provides features for data replication, load balancing, and automatic failover, which make it suitable for use in high-availability and fault-tolerant systems. Overall, PostgreSQL helps organizations to manage their data effectively, and to make informed decisions based on the insights that can be derived from that data.

### hstore

Hstore is a data type in PostgreSQL that allows users to store key-value pairs as a single value within a database column. It is a convenient way to store unstructured or semi-structured data without requiring a schema, as the keys and values can vary from one row to another. 
Hstore provides fast and efficient lookups, and its compact binary representation can also save storage space. Also, hstore provides fast and efficient lookups, and its compact binary representation can also save storage space. 

### Data Modeling

![AZN](https://user-images.githubusercontent.com/41156394/220555497-e59d93e1-2278-4d8a-8826-c82f025ed6c9.png)

#### defaults

The default's table is used to store default values.  This table is used when a new user is created to get vacation days and target time. The default's table is independent of other tables.

#### general_vacation

The general_vacation table is used to store vacation days and holidays. The general_vacation table is independent of other tables.

#### user_info

The table user_info is used to store values like vacations for one or more years. With the table user_info, the type Hstore is used several times to simulate a Java Map.

#### users

The users table is used to store user related data. A new user is added after his first login.  With the table users, the type Hstore is used to store all Microsoft app roles. 

#### month_plan

The month_plan table is used to accept or reject month plans submitted by users. 

#### requests

The requests table is used to request Vacation and GLAZ. 

#### work_time

The work_time table is used to store the working hours of each user. A user can have several working times. 

#### day_plan_data

The day_plan_data table is used to store the daily data of users. 

#### balance

The balance table is used to store the balance time for each year by user

#### messages

The messages table is used to store messages. 

## Important information

In the Database 'target time' as a markable attribute is named 'school'.