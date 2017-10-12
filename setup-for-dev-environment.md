# Development environment set-up Guide
The Requirements for development environment are as follow :
## If you are cloning from the git repository for the first time then follow these steps:

### Cloning and opening the project
1. In ur work-space create a new folder named `powwow`.
2. Using cmd in the above file location run command `git init`
3. execute the command `git remote add powwow https://github.com/PrasadSankrana/powwow-dev.git` to get the remote from our dev repo.
4. execute the command `git pull powwow master` to pull all the changes from the repo.
5. Now open STS Ide and import a existing maven project.
6. Before running a spring project make sure that u update the maven project.
7. These steps will make required changes as far as possible and good to go.

### Configuring the DB(Mysql) in application.properties file

* Make the following changes in the `applications.properties`
* UserName for the data Source that the datasource.url property has
`spring.datasource.username=<your DB name>`
* Password for the data Source that the datasource.url property has
`spring.datasource.password=<your DB Password>`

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
1. By Following the guide lines in this link we step by step can install Mysql and workBench in local system https://dev.mysql.com/doc/workbench/en/wb-installing-windows.html
2. To start Mysql Server go to respective directory in command prompt and execute command, 
for example: C:\Program Files (x86)\MySQL\MySQL Server 5.6\bin>mysqld 
3. Then check the database connection status in the MySql workbench.
***

## Installing the FrontEnd IDE
Card Url :: https://github.com/PrasadSankrana/powwow-dev/projects/2#card-4607994

1.Select any front end ide of ur choise that supports angular js and HTML(css,js) as core domain. 
2.Preferred choice  would be [PyCharm](https://www.jetbrains.com/pycharm/), [ATOM](https://atom.io/), [VC Code](https://code.visualstudio.com/download).

***

## Setting up git (version control)
Card URL :: https://github.com/PrasadSankrana/powwow-dev/projects/2#card-4609485

1. Create an account in git hub, cause we are going to use it as a Version control software in powwow development.
2. Install git for command line or an desktop app (suggestions command line). Configure the env.path and other essential features to make it run in cmd.
2)a). If u are a first time user it is good to clone the whole repository 
2)b). This is going to retain the original structure of the project into any directory. This is a single time process.
`git clone https://github.com/PrasadSankrana/powwow-dev.git <destination-dir>`.
3. Create a folder named powwow in any location and execute the command `git init`
4. Create a new remote for the repository by executing command `git remote add origin https://github.com/PrasadSankrana/powwow-dev.git`
5. If u execute `git remote -v ` u can see the remote and its urls.
6. `git pull origin master` command will pull all the changes that are available in the repo origin.
7. `git status` is going to show all the uncommited an unstashed changes in red color.
8. `git add <file name>` will add those files to staging location. Now if `git status` is executed the those red colored files which are added will be shown in green color.
9. `git commit -m "commit message"` is going to add the commits to the local branch.
10. `git push origin master` command is going to push all the local changes (diff) to central or origin branch in repo.
Note : if u could not push or get an 403 error then contact administrator and make sure that u have collaborator permissions in that particular repo.

learn more about git at https://www.codecademy.com/learn/learn-git

_Finished_ the basic steps to start with git and contribute in powwow.

**Result**
1. Maven project with the following file structure is created in workspace.

![File Structure](https://content.screencast.com/users/dasamantarao.aditya/folders/Jing/media/b99bbad9-9608-4734-95af-178062f4594b/2017-09-12_0017.png)

2. Mysql WorkBench need to be installed and can be opened to create a new server / New Db / New Tables and Query Operations

![sql server](https://content.screencast.com/users/dasamantarao.aditya/folders/Jing/media/3e179464-53cf-4d3e-80f0-1ec0a695da10/2017-09-12_0026.png)

3. Have FRONT-END IDE installed.

4. You should be able to access the git bash or git from command line. Check for push and Pull permission on the configured branch (master).
