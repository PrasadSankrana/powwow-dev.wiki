# Backend
## Architecture of Backend 
![Architecture png](https://github.com/PrasadSankrana/powwow-images/blob/master/Untitled.png)
## Configuring the back-end

1. we need to have mysql and liquibase in `pom.xml`
2. In `applications.properties` file need to include `liquibase.change-log=classpath:liquibase/liquibase-changeLog.xml`
3. Create a file `liquibase-changeLog.xml` in `src/main/resources/liquibase(new_folder)`.

* Now in application properties the following changes go 
 This line tells Spring-boot to not create the database on its own and also makes the default H2 database to overRide
`spring.jpa.hibernate.ddl-auto=none `

* This line enables you to login to H2 database through browser during development
`spring.h2.console.enabled=true`


* DataSource Url
`spring.datasource.url= jdbc:mysql://localhost:3306/all_reviews?createDatabaseIfNotExist=true`

* UserName for the data Source that the datasource.url property has
`spring.datasource.username=root`

* Password for the data Source that the datasource.url property has
`spring.datasource.password=1234`

> It is a good practice to have a clear DB for a new build of spring project. so make sure that u have no db in ur local with name as `powwow`.

***

## DataBase
* **Database used : MySql**
* **Admin DB UserName : `root`**
* **Admin DB Password : `1234`**

## DataBase Design
### required tabel's and Attributes respectively

User
* id
* user_name
* email_id
* password
* created_on
* active (default true)

UserProfile
* id
* user_id
* nic_name
* about
* age
* sex
	
Contacts
* id
* user_id
* contact_user_id
* created_on
	
ChatRoom
* Id
* send_from
* message
* send_to
* created_on
* sender_visibility
* reciver_visibility
* is_read

## ER-Diagram
_todo_

## LiquiBase support for Database

1. we are going to create DB entries for powwow using liquibase.
2. Creating tables 
http://www.liquibase.org/documentation/changes/create_table.html
3. In code u can find this at liquibase-changeLog.xml in liquibase folder.