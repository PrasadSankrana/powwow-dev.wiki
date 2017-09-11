# Backend

***

## DataBase
* **Database used : MySql**
* **Admin DB UserName : `root`**
* **Admin DB Password : `1234`**

***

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

***

## ER-Diagram
_todo_