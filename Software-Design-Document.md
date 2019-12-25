## Table Of Contents
* ## [1.Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#1-introduction)
* [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#11-purpose)
* [1.2 Scope Of The Project](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#12-scope-of-project)
* [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#13-glossary)
* [1.4 Overview Of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#14-overview-of-document)
* ## [2.Architectural Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#2-architectural-design)
* [2.1 Architecture Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#21-architecture-design-approach)
* [2.2 Technologies Used](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#22-technologies-used)
* [2.3 Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#23-class-diagram)
* [2.4 Architecture Design Of Movie Recommendation System](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#24-architecture-design-of-movie-recommendation-system)
* [2.5 Actors](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#241-actors)
* [2.6 Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#25-activity-diagram)
* ## [3. Use Case Realizations](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#3-use-case-realizations)
* [3.1 UI Design Description](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#32-ui-design-description)
* [3.2 UI Design Ideas](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Design-Document/#33-ui-design-ideas)
# 1. Introduction

## 1.1 Purpose

<p align=justify>The aim of this document is to test the behavior of a Movie Recommendation System and more details. At first, our target users are the ones who find movies that are closer to their movie tastes. Our biggest goal is to help people after successfully setting up our algorithm. We think we will change the way people view movies. There will be a dataset for our system to use effectively. Users can enter their information into the system and keep them in a database. The best part is that we will keep the movies recommended to the users in a database so that we can find out which users enjoy the same movie tastes. Users have to sign up if they want to look at users who enjoy the movies closer to them.

<p align=justify>On the other hand, our system is also free to use without registering. If you do not register, you can only see movies that are similar to your own taste, not the others.

## 1.2 Scope of Project

<p align=justify>We are going to use Python and its frameworks for this project because Python is a programming language that works very well in machine learning algorithms and has a very good interface within websites. Python is one of the easiest languages to learn and process. Clear definition of syntax; its simple interface makes it easier to read. 

<p align=justify>Another advantage of Python is its ability to access standard libraries. UNIX can be moved to platforms such as Windows and Macintosh without requiring interface changes. Python's source code is easy to maintain and allows the use of interactive modes. Another reason why Python is so popular is its wide range of operations, including data mining and deep learning.

## 1.3 Glossary
| Term  | Definitions |
| ------------- | ------------- |
| Django  | A Python-based open-source web framework developed by Django Software Foundation. |
| MVT | Model-View-Template architectural pattern that the Django framework uses. |
| PostgreSQL | A general-purpose object-relational database management system.|
| SCRUM | An agile software development methodology based on iterative and incremental approach. |
## 1.4 Overview Of Document

<p align=justify>More detailed information of the rest of the content is clarified in the below sections. Section 2.1. is the "Architecture Design Approach" which contains information about the development methodology of the project. Section 2.2 contains information about which technologies will our project have and how will we use them. Section 2.3 is the Class diagram that represents the structure of a system by showing the system's classes, their attributes, operations, and the relationships among objects. Section 2.4 contains information about the different roles of the system's architectural components. Such as "Admin Operations", "User Operations", "Prediction System ". Section 2.5 contains the activity diagram of the project that represents the workflows of activities and actions.


# 2. Architectural Design

## 2.1. Architecture Design Approach

<p align=justify>For developing the project, we have planned to use the scrum method. Scrum is a term used by people who are considered to be the development method of an application and who are working on software development. With Scrum, it will be beneficial to ensure that the observer, who possesses the characteristics aimed at developing the main objective, has a developmental structure, and to obtain a repetitive infrastructure in this process and to pay attention to the development of a modern system. 

<p align=justify>It will be possible to try to reduce this complex order as one of the most important factors will be the thought or assumption that it will be difficult to ensure that all stages are planned in a planned manner. At this point, it would be useful to evaluate the following three main items. The roles in the scrum process basically start as interaction, the product owner. The Scrum administrator is determined and the work is started considering the user or the masses of users. A system focuses on systems of interaction with managers and teams, taking into account the risk of abuse of roles.

## 2.2. Technologies Used

<p align=justify>We have planned to use Django Framework. The main purpose of the Django Framework is to facilitate the use of complex web applications. Django is designed with a policy of reusability, modularity and rapid development process. Django also provides a dynamic management panel that incorporates the basic record insertion, deletion, editing and update functions for each project. 

<p align=justify>A convenient web framework for those who want to get rid of complex databases. Django is an open-source web framework that uses an MVT architect structure written in Python programming language. The structure we call MVT is Model, View, and Template. It shows us that Django was coded in the development stage by paying attention to this structure. Also, we think to use PostgreSQL or SQLite for database design. We will decide while developing the project. The database has a very important place here because the application runs completely through the database. Thanks to the database we will be able to collect information about users and give them the information they want. For the background, we are thinking of using HTML, CSS, and javascript.



## 2.3. Class Diagram
<a href="url"><img src="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/MRE%20Class%20Diagram.jpeg?raw=true" align="center" height="800" width="720" ></a>
<br>
[Click for a better view](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/MRE%20Class%20Diagram.jpeg?raw=true)
## 2.4 Architecture Design of Movie Recommendation System


### 2.4.1 Actors

| Position| Registered User|
| ------------- | ------------- |
| Login Page| The user can log in to the system |
| User Profile Page| The user registered to the system can update his / her profile information from the Home Page |
| Home Page| The user can list the movies that are similar to the desired movie with the details. |
| Home Page| The user can add a friend |
| Home Page| The user can see his / her friends list |
| Home Page| The user can select the movies they watched for the background of User-User recommendation |
| Home Page| The user can see their friend's movie that movies tastes are similar to his / her movie taste which is performed by the machine learning algorithm |

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/registered%20user2.PNG)


| Position| Unregistered User|
| ------------- | ------------- |
| Login Page| The user can log in to the system |
| Register Page| The user can register to the system |
| Home Page| The user can list the movies that are similar to the movie they declare to the system with fewer details than the registered users. |

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/Unregistered%20User.PNG)

| Position| Admin|
| ------------- | ------------- |
| Panel| The admin can update the algorithm and dataset for better recommendations |
| Home Page| The admin can delete users |


![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/admin.PNG)




## 2.5 Activity Diagram
![act](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/Activity.png?raw=true)
<br>
[Click For A Better View](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/Activity.png?raw=true)
# 3. Use Case Realizations

![use](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/DIAGRAM.png?raw=true)
<br>
[Click For A Better View](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/DIAGRAM.png?raw=true)
## 3.1 UI Design Description
Our project's UI (User Interface) Design will contain 5 different user interactable sub-parts. They are all explained below.
<br>
* ****Login Page:**** Registered users logs in to the system by validating their own username and password.(Figure 2)

* ****Register Page:**** Users register to the system by entering their information. After this process, the system saves the user to the database as a registered user. (Figure 1)

* ****Home Page:**** The system redirects registered or unregistered users to this page. Most of the system's functionalities can be accessed from this page. (Figure 3)

* ****User Profile:**** Registered users can change their information from this page. Also, they can add or remove friends from this page.

* ****Movie Page:**** Registered or unregistered users can access this type of page by selecting any movie they want and can examine the information about the movie. Registered users can rate movies and receive suggestions from the system based on their decisions.

## 3.2 UI Design Ideas
<img src="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/REGISTER.PNG?raw=true" width="500">

* Figure 1
<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/LOGIN.PNG?raw=true" width="500">

* Figure 2
<br>
<img src="https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/HOMEPAGE.PNG?raw=true" width="500">

* Figure 3
<br>
