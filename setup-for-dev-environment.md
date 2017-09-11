# Development environment set-up Guide
The Requirements for development environment are as follow :
_TODO_

# Technology stack
The Technologies used for development of powwow :
* Spring Boot
* Angular JS
* Mysql
* Core and Advanced Java (includes jsp, servlets, spring, orm, jpa, hibernet, liquibase etc)
* Git (version Control)

# A walk through of Set_Up

_(Optional)_
If tomcat is not configured there is no problem because of spring boot handling the servers on its own.
If any issues with tomcat configurations the follow these steps.
1) To setup Tomcat visit official website here: http://tomcat.apache.org  
2) Screen shot to download specific tomcat version: ![tomcat](https://github.com/PrasadSankrana/powwow-images/blob/master/tomcatdownload.png)

***

_(required)_
The Requirements for spring hibernate and other java advanced technologies and their dependencies are taken care by spring boot and maven.
To install spring STS IDE which is built on top of eclipse with all the similar features of eclipse we can directly concentrate on business class logic rather than configuring things more than a day.

card link :: https://github.com/PrasadSankrana/powwow-dev/projects/2#card-4607936

1) Visit this spring official site https://spring.io/tools and from there u can download spring sts latest version.
2) Install it on local system.
3) create a new spring-boot-starter-project and configure the following :
* service url : http://start.spring.io
* Name : powwow
* localtion :set ur location
* Type : Maven 
* Packagin : Jar
* java version : 1.8
* language : Java
* group : com.powwow
* Artifact : powwow
* version : 0.0.1-SNAPSHOT
* Description : <powwow project>
* Package : com.powwow
_Click next_
* Spring Boot Version : 1.5.6
* Available dependencies to be added : JPA, Mysql, LiquiBase, Web.
_Click Next_
* Base Url : http://start.spring.io/starter.zip
* Full Url : http://start.spring.io/starter.zip?name=powwow&groupId=com.powwow&artifactId=powwow&version=0.0.1-SNAPSHOT&description=Project+Powwow&packageName=com.powwow&type=maven-project&packaging=jar&javaVersion=1.8&language=java&bootVersion=1.5.6.RELEASE&dependencies=liquibase&dependencies=data-jpa&dependencies=mysql&dependencies=web
_Click Finish_

***

## Configuring and installing Mysql and workBench
card url :: https://github.com/PrasadSankrana/powwow-dev/projects/2#card-4608068
1.By Following the guide lines in this link we step by step can install Mysql and workBench in local system https://dev.mysql.com/doc/workbench/en/wb-installing-windows.html

***

## Installing the FrontEnd IDE
Card Url :: https://github.com/PrasadSankrana/powwow-dev/projects/2#card-4607994

1.Select any front end ide of ur choise that supports angular js and HTML(css,js) as core domain. 
2.Preferred choice  would be [PyCharm](https://www.jetbrains.com/pycharm/), [ATOM](https://atom.io/), [VC Code](https://code.visualstudio.com/download).

**Result**
1. Maven project with the following file structure is created in workspace.

![File Structure](https://content.screencast.com/users/dasamantarao.aditya/folders/Jing/media/b99bbad9-9608-4734-95af-178062f4594b/2017-09-12_0017.png)

2. Mysql WorkBench need to be installed and can be opened to create a new server / New Db / New Tables and Query Operations

![sql server](https://content.screencast.com/users/dasamantarao.aditya/folders/Jing/media/3e179464-53cf-4d3e-80f0-1ec0a695da10/2017-09-12_0026.png)

3. Have FRONT-END IDE installed.

