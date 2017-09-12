# Backend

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

***

## DataBase
* **Database used : MySql**
* **Admin DB UserName : `root`**
* **Admin DB Password : `1234`**

## DataBase Design
### required tabel's and Attributes respectively
user
* id
* username
* mailId
* password

userProfile
* id
* userID
* NicName
* age
* sex
	
Contacts
* id
* UserProfileId
* UserContactProfileId
* createdDate
	
ChatRoom
* Id
* userId
* Message
* sendTo
* creationDate
* senderVisibility
* reciverVisibility
* isRead

## ER-Diagram
_todo_