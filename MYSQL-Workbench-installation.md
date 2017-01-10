# MySQL Installation
Navigate to  http://dev.mysql.com/downloads/workbench/#downloads and download the appropriate version for your machine.

# Conventions
We will be following a set of conventions to create our database. We don't have to follow these conventions, but we recommend our students to follow them for the following reasons:

Developers can have a better understanding of your database if you are using a set of industry standards.
Developers can create software to automate a lot of the queries if some assumptions can be made. In later chapters, you will learn about Object Relational Mappers (ORM), which are programs that other developers use to make database queries easier by providing some handy functions. These functions will only work if we have followed conventions that ORM author expects, which are primarily based on set industry standards.

# Guidelines
Down the line, you may find yourself working with a company that has set up their database conventions a little bit differently, but these are the guidelines that we feel are best for this course:

1. make the table name plural and ALL lowercase - make it plural (ex. users, leads, sites, clients, chapters, courses, modules)
2. use "id" as the primary key - name it id (also make it auto-incremented).
3. name foreign keys with singular_table_name_id when referencing to a primary key in another table name it [singular name of the table you're referring to]_id (ex. user_id, lead_id, site_id, client_id, chapter_id, course_id, module_id).
use created_at and updated_at as columns for the timestamp in EVERY table you create.
When we do things in ORM or in Ruby on Rails, it becomes extremely important that we follow these naming conventions.

# SQL
For any relational database like MySQL, you will interact with it using SQL. In the previous chapter, we learned how to design a schema for our data: we set up the collections that we needed, and we set up the relationships among tables. Now we will see the importance of relationships, and how to use SQL to adjust the data in any way we can imagine.



SQL stands for Structured Query Language, which is a programming language designed for managing data in relational databases. SQL statements are used to perform tasks; they can SELECT data, SELECT data WHERE some conditions are true, INSERT data, UPDATE data, DELETE data, and JOIN different tables together. As we go over all of the basic SQL commands, be patient. You will be learning a domain-specific language, unrelated to languages you may have previously seen. However, mastering SQL is the key to mastering the database component of your application.

# Database and SQL
We will use MAMP (or WAMP) along with MySQL Workbench to interact with our database. MAMP plays an important role by setting up two different servers -- the web server (called Apache) and the database server (running MySQL Server). These servers each run on their own port. For this chapter, we are interested in the database server. We first must figure out which port the DB server is listening to, and then we need to configure MySQL Workbench to connect to that port. Then, we can use MySQL workbench to send SQL commands to the DB server. We will walk you through the initial connection in the next tab.

# Connecting to MySQL Server
Here are simple steps on how we can get started with MySQL:

1. Open MAMP, specify which port you want the Database Server to listen to, then start the server.
2. Open up MySQL Workbench, create a new connection to the port we specified in the previous step.
Note: for Windows users, newer versions of MySQL may require 'root' as the password.