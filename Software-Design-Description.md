# Software Design Description 
## 1. Introduction 
### 1.1. Purpose
The purpose of this Software Design Document (SDD) is providing the details of project titled as "Visual Assistance for Blind People". 

First of all, our target audiences are blind or low vision people. This assistance service aims, help to disabled people in their daily life. Assistance service has online website, family relatives or volunteers will help to get information of what is standing in front of them. 

There will be two data base parts. One is Local another is Online part. Local has local variables such as contacts of the family. These informations are private. There is no need to publish other users. Also, local user can upload an image of a new face or a new object instantly. Online part has common datas. For instance, a tree or car. There will be access from web site to volunteers and user’s family relatives or friends. They can upload an image for a new item. There will be a weekly controls and updates to confirm the datas before publish to users.

On the other hand, the service provides distance concept. It will calculate the distance between user and the object. However, the program works only for objects. The user doesn’t need to know a face’s distance.
In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

### 1.2. Scope of Project
This document includes brief and complete description about the design of Project which is named as Visual Assistance for Blinde People.

We are going to use Phyton Programming Language while implementing our project. The main reason to use Phyton is that it provides us with the convenciences that it provides in the implementation process of the software development as well as its ability to work in harmony with every environment. Python programming language is a language that does not need complation like in C or C++. This reason makes Python faster than others. We prefer to use MySQLdb as a storage system. MySQLdb has a Python interface that provides secure connection between Python and the MySQL. In this way, we can use MySQL easily and safer while using Python. Because of that MySQL can work as remote database and also local database, it will help us about data storage. If our user has a network problem while using our product, it is able to work on local database to avoid service interruption with less work time.

Panels which are will be used by both users and authorized people will be programmed by using PHP programming language. The reasons for using PHP language  are that it is object oriented language, it is processed by servers and can run with MySQL perfectly. Also we will use markup languages to visualize our project like HTML5 & CSS3. Main purpose to use these is making our porject easy to use for everyone.
In this way, each part of the product we will make, will work together with using the same database to provide common work place. It is aimed to provide a better experience to users . An API that is coded by using Python language will work on the connection between platforms  and data  transmitting.

### 1.3. Glossary
Table Glossary of SDD
![](http://77.245.159.20/~visualassistance/sddgit/Glossary.png)

### 1.4. Overview of Document

Detailed information of the remaining parts' content is clarified completely in this part. 
Part 2.1. is a architectural design section which represents information about the development phase of the project. In this section, detailed explanations were identified about Class Diagram. On the other side of architectural design, user types which are related with project were explained. Basically, short explanations were identified about given authorizatioıns and permissions. Also, there are some brief information about security countermeasures and presented properties. 

In section 2.4, a map was created by defining the operation of the processes and activity diagram and a brief information about that diagram is represented. Databases which will be used were seperated into two parts and these two parts were explained.

In this project, user safety and information privacy are prioritized. So,  an article about how can we provide these things is placed into this document. 


## 2. Architecture Design
### 2.1. Project Design Approach
For developing the project, we have planned to use Python programming language for searching face, object and also for calculating the distance. Python is easy to use and the libraries of Python is current technology. The main reason to use Python is that it provides us with the conveniences that it provides in the implementation process of the software development as well as its ability to work in harmony with every environment. Python programming language is a language that does not need completion like in C or C++. This reason makes Python faster than others. We need to broadcast datas to at the same time. That’s why we prefer Python.

For keeping the datas we will use MySQL with MySQLdb. MySQL is also easy to use and the interface of that works perfectly with not only Python also website. It fits us. MySQL and Python connects each other with MySQLdb attachment. Python and MySQL are perfect match. Thus, the product at the end can include less bugs and errors and with this kind of product, it is easier to attract the people. 
 
### 2.2. Class Diagram

![](http://77.245.159.20/~visualassistance/sddgit/classdiagram.PNG)
**Figure 1 Class Diagram of Visual Assistance for Blinde People**

Figure 1 shows the relationships between connection and connection. The center of the Visual Assistance for Blind People project is object oriented. Editing and naming of undefined objects can be done by all users on the system. Customers and users can edit their personal accounts. The admin group has all the functions on the system. Admin group users can edit, delete, add and search objects. The message generation function can provide functions such as user search and message display through the table it is connected to. The editor has functions that allow users to define objects and to identify user’s guides for which they are relatives. The functions in tables are generally used to describe undefined objects. In this database system that operates on both sides of the server and local area, the importance of reaching objects is of great importance for the users. In this system where the objects need to be correctly communicated to the users, besides the artificial intelligence, there is a need for the customer and editor group.

### 2.3. Architecture Design of Visual Assistance for Blind People

### 2.3.1. Editor Operations

Summary : This system consists of the operations that editor can do for user. This is an interface that editor can create a support request. Editor also can follow the every situation of these support requests. Besides, editor can create a user list for users. 

Actor: Editor

Precondition: Editor should have an account which can reach the panel.

Basic Sequence: 

•	Editor should login to the system with username and password.
•	Editor should add a new person by clicking "Add New User" button with taking a picture of the user's face and related information about the picture.
•	Editor should identify the new person by clicking "Save" button.
•	Editor should correct the missing or wrong information about the users.
•	Editor should create a support request from the user menu by clicking "Requests and Complaints" button.
•	Editor should follow the situation of his/her support requests by clicking "My Open Requests" button from the user menu.
•	Editor should logout from the system by clicking "Logout" button.

Exception: Database error can be occurred. 

Post Conditions: None 

Priority: Low

### 2.3.2. Admin Operations

Summary : This system consists of the operations that admin can do in the behalf of his/her authorizations. Admin can reach all the information of user and change them. Thus, admin have an authorization to fix the problems.Also, admin can do deletion, correction and confirmation. 

Actor: Admin

Precondition: Admin should have an account that access the panel. 

Basic Sequence: 

•	Admin should login his/her own panel with his/her username and password.
•	Admin should confirm the objects which are waiting for confirmation by clicking "Objects" button from the menu on the panel. 
•	Admin should correct the names of the object which are written wrong from the menu on the panel.
•	Admin should see the unsolved support requests by clicking "Requests" button on the panel.
•	Admin should see the profiles of the users by clicking "Users" button on the panel.
•	Admin should assign an "Editor" role to the user by clicking "Change As Editor" button on the right of the user's row in the list of all users.
•	Admin should update the information of editors who forgets their information.
•	Admin should do synchronization operation with the locat database that is connected to the user.
•	Admin should logout from the system by clicking "Logout" button.ş

Exception: Database error can be occurred. 

Post Conditions: None 

Priority: Low

### 2.3.3. Reporting System

Summary : Users and editors should follow the result and solution process of the situations which they found wrong by reporting them. Thus, system becomes better and provides a better user experience. Likewise, missing parts that are identified by users and editors should be reported too. Users should know whether an action is performing on these issues or not.

Actor: Editor, user, admin

Precondition: Actors should have the product.

Basic Sequence: 

•	User should enter the reporting system and create a new report.
•	Admin should give an answer to the issue which is reported by user after it was examined.
•	Users should follow the issues and works on them by report.
•	System should give a detailed information about the report after it is completed.

Exception: Database error can be occurred. 

Post Conditions: None 

Priority: Medium 

### 2.4. Activity Diagram 

![](http://77.245.159.20/~visualassistance/sddgit/ActivityDiagram.png)
**Figure 2 Activity Diagram of Visual Assistance for Blind People**

Figure 2 shows how Visual Assistance for Blind People sytsem Works as an activty diagram. After the program is started, the user is redirected to the start page. Firstly, the services are checked as soon as they start working. It is important that the camera and headset connections are working. In case our services and connections are not active, the system provides return. When connected, the image processing process starts. The main focus of our system is to enable the user to walk. If the system sees an obstacle during image processing, the user is notified when the buzzer is activated. If the obstacle is still closing the area of our user, the warning is activated again. In cases where there is no obstacle, users can continue their movements without warning. We are looking for simple and useful ways to ensure that users can walk in this logic process without being harmed.

### 2.5. Database Diagram

![](http://77.245.159.20/~visualassistance/sddgit/global.PNG)
**Figure 3 Database Diagram of Visual Assistance for Blind People in Global**

Figure 3 shows the database diagram of the Visual Aid for the Visually Impaired System. The sections where the Editor, User and Admin tables are separated by the types of users in the system. User table space for the visually impaired. The people in the Customer table were identified as people working in the website and development area. Users created in the Editor table are users dedicated to identifying unidentified objects that are shared on the website. Object table for each object in a detailed way to record the database according to the type. The Directory Table enables the visually impaired user to register his contacts with his face recognition system. The Ticket Table and Message Table are working together. A section dedicated to communicate with users who have problems through the website.

![](http://77.245.159.20/~visualassistance/sddgit/local.PNG) 
**Figure 4 Database Diagram of Visual Assistance for Blind People in Local**

First of all, the reason of our 2 different database design is to keep minimum data at the local and to obtain a fast running system. Admin, Costumer, and Ticket and Message tables were not used in the local database compared to server side. In this way, we keep user information, information about the objects and the guide in the local section. The table and data density in the server area will increase in quantity over time, but users need to operate their devices without interruption. Considering the performance and battery life of the product, one of the places where we should be thrifty in the system is the database.
2.6. Use Case Realizations

![](http://77.245.159.20/~visualassistance/sddgit/UseCaseRealizations.png)
**Figure 5 Components of Visual Assistance for Blind People**

### 2.6.1 Brief  Description of Figure 5
In Figure 5, two main modules and their properties are stated. These are GUI Desigb and Synchronization Mode. These modules have five sub-modules in total. Detailed information is given below.

### 2.6.1.1. GUI Design

### 2.6.1.1.1. Admin Panel

The admin panel will be done using PHP programming language. Admin will be able to access users' data through the panel. This panel shows user settings and also editing panel in it. In this way, the user will get help with that. Design will be done using HTML5 & CSS3 as much as possible to give the user a better experience. JAVASCRIPT will be consulted where necessary. Access to admin panel will be possible with username and password. Extra security measures will be taken after the test plan has been completed.

### 2.6.1.1.2. Editor Panel

Editor panel is a panel that can be used by relatives of the user. Editor panel will be done using PHP programming language. The support panel can be created via the editor panel and these requests can be checked regularly. In addition, password change operations can be performed. A list of contacts will be available to the user and a new contact will be available from the editor panel. The actions will be performed on the local server. When the synchrozation mode is activated, it will only transfer the necessary data to the global server. Editor will be able to add new object through panel.

### 2.6.1.1.3 Reporting Panel

The reporting panel is a separate panel where the only editors can log in with their user name and password and report errors about the system. Admin has given the priority especially this matter. This part was added to the project considering the development of the project. In this way, the users are intended to transfer their experiences better. With these reports, developer teams develop better.

### 2.6.1.2. Synchrozation Mode

### 2.6.1.2.1. Time Control

This sub-module is included in the project for the realization of synchrozation without being installed on the system. By creating a queue at the times determined by the system, data will be exchanged by running an API between all user devices registered in the system by performing a synchronization between the global and local database. Therefore, the time control will perform a healthier process by determining the hours we will load on our server.

### 2.6.1.2.2. Result Info

This sub-module is intended for the purpose of transmitting information to the user. All synchrozation processes that are performed regularly in the database will be recorded with time and date formats and this information will be displayed in the editor panel. When a setback occurs, the result information can be checked and the necessary operations can be done manually. If the system makes synchrozation, the user will be informed regularly about this situation.
