## Overview
BugQuery uses a MySQL database in order to store its queries, posts, etc.
In this guide we will cover the following:
* Setting up a connection to the database
* Importing posts from StackOverflow to the database

## Setting up a connection to the database
BugQuery uses a properties file in order to store the login information for the database. It is located in `BugQueryServerSide/src/main/resources/application.properties`. For your convenience, an example properties file was uploaded to the repository under `BugQueryServerSide/src/main/resources/application.properties.example`.
* `spring.datasource.url` - This is the address of the database server. Since we use JDBC and MySQL, the format we use is `jdbc:mysql://<server_ip>:<server_port>/<database>`
* `spring.datasource.username` - Username for MySQL
* `spring.datasource.password` - Password for MySQL

## Importing posts from StackOverflow

### Requirements
* About 150GB of available space (depends on StackOverflow's dump size)
* StackOverflow dump (can be downloaded [here](https://archive.org/details/stackexchange), under `stackoverflow.com-Posts.7z`)
* A MySQL server (obviously