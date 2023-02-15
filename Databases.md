# Contents

1. [Memcached](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Databases#memcached)
   1. [How we used Memcached in our project](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Databases/_edit#how-we-used-memcached-in-our-project)
1. [PostgreSQL](https://github.com/LokCenter/AZN_Spring_WebClient/wiki/Databases#postgresql)
    1. [What problem does PostgreSQL solve?](#what-problem-does-postgressql-solve)
    1. [Data Modeling](#data-modeling)

## Memcached

[Memcached](https://memcached.org/) is a high-performance, distributed caching system that is used to speed up dynamic web applications by reducing the number of times data needs to be fetched from a database or other storage system. It is now widely used by many large websites, including Facebook, Wikipedia, and Twitter.

Memcached is designed to store key-value pairs in memory, making data retrieval fast and efficient. It is often used to cache data that is expensive to compute or fetch from a database, such as user authentication data, session data, or frequently accessed data. By storing this data in memory, it can be accessed much faster than if it were stored on disk, reducing the load on the backend database or storage system and improving the overall performance of the application.

Memcached is a distributed system, which means that it can be scaled horizontally to handle large volumes of data and requests. It operates in a client-server architecture, where one or more client applications communicate with one or more Memcached servers to retrieve and store data. This allows the system to be highly available, fault-tolerant, and scalable, with multiple servers sharing the load and providing redundancy in case of server failure.

### How we used Memcached in our project

## PostgreSQL

[PostgreSQL](https://www.postgresql.org/) is an open-source, object-relational database management system that uses and extends the SQL language. It is known for its reliability, robustness, and adherence to SQL standards, and is used by many large organizations, particularly in the scientific and academic communities. PostgreSQL can handle a wide variety of data types and supports complex queries and data analysis.

### What Problem Does PostgresSQL Solve?

PostgreSQL solves the problem of managing and storing large amounts of structured and unstructured data in a way that is efficient, reliable, and scalable. It provides a way to organize, retrieve, and manipulate data in a way that can be easily queried and analyzed. It is particularly useful for applications that require a high degree of data integrity and consistency, such as financial systems, e-commerce websites, and scientific research databases. PostgreSQL also provides features for data replication, load balancing, and automatic failover, which make it suitable for use in high-availability and fault-tolerant systems. Overall, PostgreSQL helps organizations to manage their data effectively, and to make informed decisions based on the insights that can be derived from that data.

### Data Modeling