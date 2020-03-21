# 1.Introduction

In this document, we will define our actions and use cases with test plans.

## 1.1 Overview

System features and use cased of the Movie Recommendation System are planned to be tested. Requirements, functions and more details had been determined in SRS and SDD documents before.

## 1.2 Scope

This document includes existing interfaces, integration of all functions.

## 1.3 Terminology

| Term  | Definition |
| ------------- | ------------- |
| GUI| Graphical User Interface |
| UI| User Interface |
| ML| Machine Learning|
| DB| DataBase|

# 2.Features To Be Tested

This section gives a brief description and lists of all the major features to be tested. Movie Recommendation System has 2 main parts which are Registered, User and Non-Registered User. For each major feature, there will be a Test Design Specifications added as a section.

## 2.1 Graphical User Interface (GUI)

Most of the features of our project related to GUI. GUI contains a login page, register page, movie pages, and movie detail pages. There are 2 main parts of GUI which are Registered and Non-Registered parts. If the user registered to the system, they can access all of the pages with Movie Like Button, User Similarity and Add Friend. They should like the movies in order to get recommendations related to their likes. They should also add friends and like a movie in order to see the movie taste similarity between their friends and also they should add friends to see this. If users are non-registered, they can't access Like Buttons and User Similarity. They have to write the movie name one by one and choose one of them and see the details of that movie. Of course, they can't see the movie similarity between users because they are not registered.


# 3. ITEM PASS/FAIL CRITERIA

This section describes the general rule to use to decide then a test case passes and when it fails.

## 3.1 Exit Criteria
The product will be considered successful when we accomplish the functionalities that we pre-determined. Those functionalities can be found in our SRS and SDD documents.

- %100 of the test cases are executed
- %99.9 of the test cases are passed
- All High (H) and Medium (M) priorities of test cases passed


# 4. References


# 5. Test Design Specifications

## 5.1 Graphical User Interface (GUI)

### 5.1.1 Subfeatures to be tested

#### 5.1.1.1 Register Button (GUI.REG.BTN)

If a user wants to be registered to the system and use its exclusive contents, he/she could do it by entering the specified information that the system requires. Such as First name, last name, email, password.If the inputted values are valid. (System checks whether they are valid or not) The user registers to the system successfully. This button also redirects the user to the homepage after a successful registration.

#### 5.1.1.2 Login Button (GUI.LOG.BTN)

If the user has an account for the system already(Registered already), he/she can access the system's exclusive contents by inputting the required information. These pieces of information are the username and password of the user. If the inputted values match the values in the database, the user logs in.

#### 5.1.1.3 Don't have an account Link (GUI.ACC.LINK)

This link only redirects the user from the login page to the register page.

#### 5.1.1.4 Forgot Password Link (GUI.FORGOT.LINK)

If the user has an account but can not remember his/her password, he/she can reset his/her own password by clicking this link that is on the login page. With this link, the user enters its email and then the system sends a link to that inputted email address. When the user clicks that link that sent by the system. He/she encounters with a password reset page where he/she can reset the account's password. This is a multiple-step process, it has several sub-functionalities. Thus, more buttons such as;
* Email Submit Button(In order to send the link to the inputted mail)
* Change Password Button

#### 5.1.1.5 Like Button (GUI.LIKE.BTN)

Users can use Like Button only if the user has an account. With this button, the user can like the movies and the movie name is written to the database. Then, in order to run the recommendation algorithms, parse the data from that table and perform the algorithm.

#### 5.1.1.6 Get Recommendation (GUI.RECOMMENDATION.LINK)

When the user likes movies, there will be a link which is Get Recommendation button. With this button, users can get movie recommendations related to their likes.

#### 5.1.1.7 Add Friend (GUI.FRIEND.LINK)

Users can add a friend. This feature provides us to perform the machine learning algorithm which is about user similarity. With this feature,  we can provide users to see their similarities between their friends.

## 5.1.2 Test Cases

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.REG.BTN| 3.1 | H| Select 'Register' button and there will open register page


| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.LOG.BTN| 3.1 | H| Select 'Login' button and there will be opened login  page

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.ACC.LINK| 3.1 |L| Select 'Don't have an account' link and there will be opened register page

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.FORGOT.LINK| Graphical User Interface | H| Select 'Forgot Password' button and we will send a link to email in order to change passwords if users forgot

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.LIKE.BTN| 3.1 | H| Select 'Like' button in an order running the algorithm of the recommendation which is in the 'Get Recommendation' Page

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| GUI.RECOMMENDATION.LINK| 3.1 | H| Select 'Get Recommendation' link and there will be opened a page which people can see the suggested movies according to the movies they like

## 5.2 DataBase (DB)

### 5.2.1 Subfeatures to be tested

#### 5.2.1.1 LoginQuery (DBS.LGNQRY)

The user will write the username and password. If that is correct, they will see the main page.

#### 5.2.1.2 RegisterQuery (DBS.REGQRY)

The user will write the username, password and more details about him. The query will go to the database and keep it there.

#### 5.2.1.3 LikeQuery (DBS.LIKEQRY)

Users will like the movies. In each like, the movie name will be written to the database in order to get movie recommendations.

#### 5.2.1.4 AddFriendQuery (DBS.FRIENDQRY)

User will add a friend and that will be written to the database in order to get user similarity

### 5.2.2 Test Cases

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| DBS.LGNQRY| 3.1 | H| This query is for logins
| DBS.DBS.REGQRY| 3.1 | H| This query performs user to register
| DBS.LIKEQRY| 3.1 | H| This query is for movie likes and in order to get movie recommendations
| DBS.FRIENDQRY| 3.1 | H| This query is kept the user's friends and then give them a similarity between their friends

## 5.3 Machine Learning(ML)

### 5.3.1 Subfeatures to be tested

#### 5.3.1.1 Cosine Similarity (ML.COS_SIM)

This is all about the backend of the program.

### 5.3.2 Test Cases

| TC ID| Requirements| Priority | Scenario
| ------------- | ------------- | ------------- | ------------- |
| ML.COS_SIM.1| 3.1 | H| If the user writes the name of the movie to the textbox, they will get the highest 10 movies that similar they write.
| ML.COS_SIM.2| 3.1 | H| If users add friends, they will get similarities between him/her. This is also performed by the cosine similarity
| ML.COS_SIM.3| 3.1 | H| If the user registered, they will like movies. Then if they select 'get recommendations', they will get the highest 8 movies that they liked before

## 6. Detailed Test Cases

### 6.1 GUI.REG.BTN
| TC ID| GUI.REG.BTN|
| ------------- | ------------- |
| Purpose | Register the user to the system|
| Requirements | 3.1|
| Priority | High|
| Estimated Time Needed | Less than 1 minute |
| Dependency | Server must be running |
| Setup | - |
| Procedure | Click the register button from the homepage to redirect to the registration page, then click "Register" button after inputted your information validly |
| Cleanup | Successful registration / Exit

### 6.2 GUI.LOG.BTN
| TC ID| GUI.LOG.BTN|
| ------------- | ------------- |
| Purpose | Log the user to the system|
| Requirements | 3.1|
| Priority | High|
| Estimated Time Needed | Less than 1 minute |
| Dependency | Server must be running |
| Setup | - |
| Procedure | Click the login button from the homepage to redirect to the login page, then click the "Login" button after inputted your information validly |
| Cleanup | Successful user validation from database / Exit

### 6.3 GUI.ACC.LINK
| TC ID| GUI.ACC.LINK|
| ------------- | ------------- |
| Purpose | Redirect the user to the registration page |
| Requirements | 3.1|
| Priority | Low |
| Estimated Time Needed | Less than 1 minute |
| Dependency | Server must be running |
| Setup | - |
| Procedure | Click the "Don't Have An Account" link from the Login page |
| Cleanup | Redirection to the page

### 6.4 GUI.FORGOT.LINK
| TC ID| GUI.FORGOT.LINK|
| ------------- | ------------- |
| Purpose | Reset the password of the user if the user wants to change the password of his/her account|
| Requirements | 3.1|
| Priority | High|
| Estimated Time Needed | 1 - 5 minutes |
| Dependency | Server must be running / Email of the user must be valid |
| Setup | - |
| Procedure | Click the "forgot your password" link from the Login page |
| Cleanup | Successful password reset / Exit

### 6.5 GUI.LIKE.BTN
| TC ID| GUI.LIKE.BTN|
| ------------- | ------------- |
| Purpose |If user wants to get recommendations, he/she has to like the movies |
| Requirements | 3.1|
| Priority | High|
| Estimated Time Needed | Less than 2 seconds |
| Dependency | Server must be running |
| Setup | - |
| Procedure |Click 'Like' sign  |
| Cleanup |Like / If you liked before; dislike  |

### 6.6 GUI.RECOMMENDATION.LINK
| TC ID| GUI.RECOMMENDATION.LINK|
| ------------- | ------------- |
| Purpose |When user likes movies, if they want to get recommendations, they should use this feature from the webpage |
| Requirements | 3.1|
| Priority | High|
| Estimated Time Needed | Less than 10 seconds |
| Dependency | User must like at least 8 movies |
| Setup | - |
| Procedure |Click 'Get Recommendations' link  |
| Cleanup |User goes to another page which they get recommendations  |