# 1. Introduction 
## 1.1.	Purpose

 This document describes visual asistance service for blind or low vision people. This asistance service aims to provide a life without hindrances for disabled people. There are classifications for this service to be installed on the system. 
 This visual asistance service has two cameras to see faces and objects. Also calculate the distance where the object is and sends the information to the headphone. The Sofware Requirements Specification document (SRS) describes the hardware and software (functions and it’s activity).         

## 1.2.	Scope of Project

 The system we want to develop is used with different characteristics of different companies in the World. Some companies transfer the objects to the users via the server, some of them just working on the users by reading the text on paper. The most advanced system for visually impaired people has been developed by the company OrCam. The company can provide information about objects with the glasses they use. The difference between the projects we develop as software is minimal. In this project, the most significant feature of our own project compared to other companies is the price difference. According to sources, the price of this product is around 50 thousand dollars. A blind person must have very good income to buy this product. But in projects developed for people in need of help, those with low financial conditions should also have. Therefore, if we can fulfill the promises we want in the project we will develop, we would like to present it with an appropriate sales price.

### 1.2.1.	What We Do 

•	Image processing; identify objects that the camera sees.

•	Distance measurement; measuring the distance without hitting objects by seeing the objects around the user while on the move.

•	Audible warning depending on the distance of objects; report the situation by making a user with a buzzer after the distance measurement.

•	Audible warning system; A warning mechanism that converts the text into a sound by finding the objects found in the library after image recognition.

### 1.2.2.	What We Will Do For

•	Visually impaired

•	People with vision difficulties

### 1.2.3.	What Are Our Goals

•	To enable a visually handicapped person to walk as far as possible without the need of a staff member.

•	To ensure that users do not hit when approaching objects. Active distance measurement allows the user to walk without hitting obstacles.

•	These objects to recognize certain objects; car, sheet, garbage containers, etc. Improved alert with advanced object recognition algorithm.

•	Alert (3 meter - 2 meter - 1 meter) when approaching objects.

•	The system should be able to select the objects by actively examining all aspects of the image being monitored and to inform the users of the obstacles.

•	To ensure that the visually impaired people have a product by keeping the costs low.
Compared to other firms working on the same problem, we need to produce a cheaper product to meet the needs of consumers. Our goal is that the people who need; visually impaired people to buy the product.

## 1.3.	Glossary 
 
Table 1 Glossary of SRS 

Term 	Definition 
Software Methodogy 	The software methodology determines how the project progresses and how it works.
Stakeholders 	Any person or company who has rights on the project. 
Software Development Lifecycle 	Terminology that defines the phases of the software development. 
 
## 1.4.	Overview of Document

 Dökümanın ilk kısmında genel olarak amaçlarımızdan ve hedeflerimizden bahsetme imkanı bulduk. Bunların yanı sıra kimler için bu projenin yapıldığı ve daha önce bu tarz çalışmalar yapan firmalardan farkımızı anlatmaya çalıştık. Dökümanın devamında ise geliştiricilerin anlayacağı terimler kullanılarak yazılım gereksinimlerinden bahsederek, yazılımın işleyişi hakkında gerekli bilgileri vereceğiz. Aynı zamanda kullandığımız metodoloji hakkında ayrıntılı bilgiye yer vereceğiz. 

# 2.	Overall Description
## 2.1.	Product Perspective

 This product will develop for blind or low vision people. The aim of this service is to help someone blind or low vision however, this service works with the stick. The most important purpose of this service which will process broadcast, is to protect the user from a possible accident. If user wants to open an account to relatives, the relative or close family member can introduce contacts to this service, in this way the software recognize the contact and tell the user. 
 This contact list prepared by relative of the user. A support system will be created considering the bug’s. At the same time, a reporting system was considered considering the possibility of taking the project further.

##2.2.	Development Methodology

 The methodology we plan to use when developing the project is the agile software methodology. In the interviews we had before, we had access to a few people to help us.
 Agile software development; It is necessary to implement the activities of the software development process in a recursive manner and gradually improve the software product by using the values created by Agile union and by applying the principles.
 We prefer this methodology as it should be a project developed with the user. After sharing the demos we need to take regularly, we will be able to get a project process that is open to change and development according to the user's ideas.

## 2.3.	User Characteristics
### 2.3.1.	User

2.3.1.1.	User must be blind people

### 2.3.2.	Editor

2.3.2.1.	The editor must be a relative of the user

2.3.2.2.	Editor must have enough authority to use system on the software.

### 2.3.3.	Admin

2.3.3.1.	Admin must have knowledge of software maintenance process.

2.3.3.2.	Admin must have enough authority to edit user data on the software.

2.3.3.3.	Admin must have knowledge of software platform.

# 3.	Requirements Specification
## 3.1.	External Interface Requirements
### 3.1.1.	User Interface

There are not any external user interface requirements.

### 3.1.2.	Editor Interface

The required interface will be designed with HTML5 & CSS3. It needs a computer and  a web browser. The user must have a user name and password to access the interface.

### 3.1.3.	Admin Interface

The required interface will be designed with HTML5 & CSS3. It needs a computer and a web browser. In order to access the interface, you must have a user name and password with admin authority.

### 3.1.4.	Hardware Interface

There are not any external hardware interface requirements.

### 3.1.5.	Software Interface

There are not any external software interface requirements.


### 3.1.6.	Communications Interface

There are not any external communications interface requirements.

## 3.2.	Functional Requirements
### 3.2.1.	Login System Use Case

Use Case :

•	Login as Editor

•	Login as Admin

•	Forgot Password

•	Logout

Diagram : 
 
Figure 1 Login System’s Use Case Diagram

Brief Description:

Persons with editor and admin authority will be able to use the login system. There are two separate panels defined in these two roles. Both user types will be logged in with the user name and password defined. If users forget their passwords, the system can send e-mail to the registered address and request a password change. Users will be able to leave their user accounts when needed.

Initial Step by Step Description:

1.	The editor logs in with the appropriate username and password.

1.1.	If the editor's username and password are invalid, they will be redirected to the login page again.

2.	Admin will log in with the appropriate user name and password

2.1.	If the username and password of the admin are invalid, they will be redirected to the login page again.

3.	. Admin or Editor can click “Forgot Password” button.

3.1.	If the admin or editor clicks on the "Forgot Password" button, the system will ask the user the email address registered in the system

3.2.	The system will send a special link for the password change to the email address entered by admin or editor.

3.3.	After clicking the link, password and password repetition will be requested.

3.4.	The new password entered will be updated in the system.

4.	 All users will log out of the system

# 4.	Software System Attributes
## 4.1.	Scability

All actors of the system must be warned when there is a change in the system. 

## 4.2.	Adaptibility

Every corrected data that is entered by editor must be saved in database system in the appropriate tables of database.

## 4.3.	Usability

When the users such as editors or admins enters their attributes wrong, an error message should be displayed that explains the reason why the users failed.

## 4.4.	Performance

Appearance time of the interfaces should not be more than 3 seconds.