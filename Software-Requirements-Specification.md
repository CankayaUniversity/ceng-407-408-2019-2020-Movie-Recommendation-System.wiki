## Table Of Contents
### [1.Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#1introduction)
* [Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#11-purpose)
* [Scope Of The Project](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#12-scope-of-the-project)
* [Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#13-glossary)
### [2.Overall Description](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#2overall-description-1)
* [Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#21-product-perspective)
* [Memory Constraints](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#22-memory-constraints)
* [Operations](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#23-operations)
* [Site Adaptation Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#24-site-adaptation-requirements)
* [Product Functions](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#25-product-functions)
* [User Characteristics](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#26-user-characteristics)
* [Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#27-use-case-diagram)
### [3.Specification Of Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#3specification-of-requirements)
* [3.1.External Interface Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#31-external-interface-requirements)
* [3.1.1.User Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#311-user-interfaces)
* [3.1.2.Hardware Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#312-hardware-interfaces)
* [3.1.3.Software Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#313-software-interfaces)
* [3.1.4.Communication Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#314-communications-interfaces)
* [3.1.5.Performance Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#315-performance-requirements)
### [3.2 Software System Attributes](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#32-software-system-attributes)
* [3.2.1.Portability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#321-portability)
* [3.2.2.Performance](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#322-performance)
* [3.2.3.Adaptability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#323-adaptability)
* [3.2.4.Safety Requirements](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#324-safety-requirenments)
### [4.Planning](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#4planning-1)
### [5.Conclusion](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/wiki/Software-Requirements-Specification#5conclusion-1)
# 1.Introduction

## 1.1 Purpose
<p align=justify>This document describes the Movie Recommendation System which is a web app that uses various prediction algorithms to propose their users' new movies according to their movie tastes. Also, the app will be compatible with mobile devices too. In this document, our main goal is to explain our project's requirements and functionalities. The purpose of this project is to help people to find new movies to watch and share their movie interests with other people and with their friends.

## 1.2 Scope Of The Project
<p align=justify>People used to have a hard time finding a movie that suits them. Because until 10 years ago, how could we set up a fast algorithm when our computers were not running fast? Even though people found such algorithms, we couldn't implement them because our calculations powers were slow. With the development of technology, such algorithms that could work fast began to be developed. Even though we don't realize this, they offer something every day. 

<p align=justify>The aim of this project is to propose movies using specific algorithms according to the movies people like. Recently, similar systems have been used by large companies such as Amazon, Netflix, and Spotify. Netflix uses a system similar to this, but only for movies on its own platform. IMBD also uses this system and they have large datasets of movies, but they offer to a movie by looking at the movie user write to the system and give the movie name that similar to user wrote. This is a user-based system. In our project, we aim that use both User Based and Item Based.

User will have 2 choices:
- Find movies similar to the movie that the user writes to the system.
- The system recommends movies based on user's movie preferences(whether he/she pressed the like button of a movie) and proposes similar movies to them.

## 1.3 Glossary
| Term  | Definitions |
| ------------- | ------------- |
| User  | The person who uses and interacts with the system. |
| Guest User  | The person who can interact with the system, but can not use all of its functionalities. |
| Registered User  | The person who can interact with the system and also can use all of its functionalities. |
| Django  | A Python-based open-source web framework developed by Django Software Foundation. |
| MTV | Model-Template-View architectural pattern that the Django framework uses. |



# 2.Overall Description

## 2.1 Product Perspective

<p align=justify>Movie Recommendation System is a website that recommends movies to people. Users registered can see the similar movies they watched and liked. Also, they can get new movie recommendations based on what they like from the system.They can easily find the movies they want and watch from other platforms.

## 2.2 Memory Constraints

Movie Recommendation System can be reached from any computer that connects to the internet.

## 2.3 Operations

<p align=justify>Users can use the system even if they are not registered. If the user is not registered to the system, he/she can only search for a movie that he/she wants to and browse among all movies but that is it. If the user registered to the system, he/she can rate(like) movies they want to and after the user likes at least 8 movies. The system recommends movies that are similar to those of previous rated movies.

## 2.4 Site Adaptation Requirements

<p align=justify>People can use our system even if they are not registered. If they are registered, they can be able to use more features of the system.

## 2.5 Product Functions

Movie Recommendation System is going to have different product functions. Those product functions explained one by one in the below sections.

### Home Page

- Users can use the system even if they don't register or log in to the system. 
- If they write the name of the movie they watch and enjoy, the system will give them similar movies with the percentage of similarity. 
- With the register button, they can register to the system from the register page.
- If the user already has an account he/she can log in with the login button from the login page.
- Users can logout from the system.
- Users can browse among several movie genres.

### Movie Page

- Users can display information about the selected movie.
- Registered users can rate(like) the selected movie in order to get more recommendations.

### Login Page

- Users can log to the system using their predefined information at the registration process on the register page.
### Register Page

- Users that want to use the system's all functionalities enter their information here and it is recorded on the database.

## 2.6 Constraints

The movie Recommendation system is designed for users from all around the world. So our system will support only the English language.

## 2.7 User Characteristics

Our system's language is English so, users should understand English if they want to use the system.

## 2.8 Use Case Diagram
![ucd](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/master/IMAGES/ucd_latest.PNG?raw=true)
# 3.Specification of Requirements

## 3.1 External Interface Requirements

### 3.1.1 User Interfaces

Movie Recommendation System is a web-based project. We will use bootstrap for better User Interface.

### 3.1.2 Hardware Interfaces

Users that want to use the Recommendation System must have :

- At least 1 GB of Ram
- Minimum 1 CPU
- Internet Connection

### 3.1.3 Software Interfaces

Any device that can access the internet can use our system. We recommend using Google Chrome while using the system.

### 3.1.4 Communications Interfaces

User needs to have an internet connection and a web browser. 

### 3.1.5 Performance Requirements

Internet Connection Speed is not so important to use our system. Having a connection is the most important thing.

## 3.2 Software System Attributes

### 3.2.1 Portability
<p align=justify>In Movie Recommendation System, we will use Django, Vue.js, and Bootstrap. Users can access our web-based application from their devices both mobile or stationary.

### 3.2.2 Performance

Performance is based on server density and internet connection. 

### 3.2.3 Adaptability

Users can use our system from the time they log in to our website. Registered users will have more features available.

### 3.2.4 Safety Requirements

There is no big deal for safety because users will not share all their pieces of information to the system. They just want to get recommended movies.

# 4.Planning

| Task| Team Members |
| ------------- | ------------- |
| Machine Learning| Kaan Önder |
| Web Front-End  | Doruk Gürsey - Önen Emre Can - Berke Saka |
| Web Back-End  | Kaan Önder - Doruk Gürsey - Önen Emre Can  |
| Advertisement| Berke Saka |

# 5.Conclusion

<p align=justify>This software document contains more details about the project. The software we will use, the movements of the users who will use the system, which team member is responsible for which task are stated in this document. Thanks to this document, it will be easier for us to do the project, and when we forget something or want to remember, we will be able to go back and continue the project by looking at this documentation.