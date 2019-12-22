## Abstract

<p align=justify>The aim of this project is to develop a system that can offer movie advice to people looking for movies they like or looking for similar ones they love. In this document, we will present to you what is our project will bee look like, what are the algorithms that we may use and who uses these algorithms.

## 1.Introduction

<p align=justify>Over the past 5 years, watching movies and series on digital platforms is now a part of our lives. While the film industry is slowly losing its influence, watching movies on the Internet and paying less for it is becoming a better and easier method for everyone. With the increase in our internet speeds, we are now able to watch movies or series from various platforms very comfortably. Some companies that foreseen this development have increased their investments in this field and have become the pioneers of this sector[1].

<p align=justify>As we can see from the Figure 1, the internet movie watching sector has increased over the years and will continue to increase at the same speed.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/1.png)

**<p align=center>Figure 1**

## 2.What Is a Recommendation System?

<p align=justify>Recommendation System is a system that tries to predict a user's responses to options or offer a suggestion to the user based on their previous actions. It has become more popular in recent years. It has started to be used in various fields ranging from products found on e-commerce sites to the music industry. The majority of e-commerce sites such as eBay, Amazon, Alibaba use suggestion systems to try to sell their favorite products to customers or like them. Given that 35% of Amazon's revenue comes from the suggestion engine, we may agree that recommendation systems are a wonderful technology[2].

## Recommendation System Algorithms

There are basically 4 important recommendation systems.

- Content-Based Filtering Systems
- Collaborative Filtering Systems
- Popularity Based Recommendation Systems
- Hybrid Recommendation Systems

### Content-Based Filtering Systems

<p align=justify>This method is based on the users' preferred options and the content of those options. It attempts to recommend products that are similar to the products the user has liked in the past. 
So it works as follows; "If you like product A, you like product B" [3].

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/ccc.PNG)
**<p align=center>Figure 2**



### Collaborative Filtering Systems

<p align=justify>This method is based on analyzing the user's activities, behaviors or preferences and gathering information about them. Its most important feature is that it combines the information it collects and analyzes, based on its similarity with other users, to predict what they will love. The underlying theory is; It is assumed that individuals who have similar preferences in the past will make the same choices in the future[4].

<p align=justify>If they want to understand better, let me think you an example. User1 chose A,B,C and User2 choose B,C,D. It is obvious that User1 will prefer D and User2 will prefer A in the future. This is exactly what the system does.

_There are 2 types of Collaborative Filtering Systems_ :

- User-Based Collaborative Filtering

<p align=justify>This algorithm is based on associating similar customers. It works quite well but takes a long time to work. It is difficult to implement this algorithm for large platforms.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/3.PNG)
**<p align=center>Figure 3**


- Item Based Collaborative Filtering

<p align=justify>So instead of finding the similarity among users, we focus on product similarity. With this algorithm, we can easily recommend similar items to the customer who purchases any item. It works faster than User-User Collaborative Filtering and easy to implement to the platforms.

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Movie-Recommendation-System/blob/test/4.PNG)

### Popularity Based Recommendation Systems

<p align=justify>Works based on popularity. Current products that are instant trending are used. For example, if 90% of newly registered members have purchased A, this product may be offered to the other newly registered user.

### Hybrid Recommendation Systems

<p align=justify>As a result of recent researches, it has been found that combining Collaborative Filtering Systems and Content-Based Filtering Systems will be more effective. It is not very common yet.

# 3.Who Uses Recommendation Systems?

### Netflix

<p align=justify>Netflix, according to the Statista report, reached approximately 150 million available in the first quarter of 2019. What Netflix does is it makes predictions based on users' viewing histories and the scores they have given to movies.
Taking advantage of big data and artificial intelligence, Netflix; analyzing the monitoring activities of millions of users every day; yet you can really guess what you want to watch, even when you don't even know what you want to watch. Its most important innovation in recent years is; while offering a film to users with different picture covers[5]. If User1 likes romantic movies, they recommend an action film with a romantic picture cover. The cover pictures of the films are made by AI Models, not physically from the employees [6].

### Amazon

<p align=justify>Amazon is one of the companies that do Recommendation System best and earn the best money from it. 35% of this company's revenue comes from the Recommendation Systems. Because the existing algorithms are too hard to perform in a huge data like Amazons', They have developed their own algorithms. How Amazon's algorithm works are still unknown. This algorithm based on the Item Based Collaborative Filtering[7].

### Spotify

<p align=justify>Spotify is also at the top of the music industry. It gives each audience a personalized listening experience. It has more than 100 million users. Each week, Spotify presents a list of songs that users are likely to like, called _Weekly Discover_. It uses Collaborative Filtering in order to recommend a song to the people. Also, they use Natural Language Processing for analyzing the lyrics of the songs in order to good suggestions [8].

### References
 - [1] https://www.sheffieldav.com/education/how-internet-changing-filmmaking-industry
 - [2] https://towardsdatascience.com/introduction-to-recommender-systems-6c66cf15ada
 - [3] https://medium.com/@cfpinela/content-based-recommender-systems-a68c2aee2235
 - [4] https://realpython.com/build-recommendation-engine-collaborative-filtering/
 - [5] https://help.netflix.com/tr/node/100639
 - [6] https://www.wired.co.uk/article/netflix-data-personalisation-watching
 - [7] https://aws.amazon.com/tr/blogs/big-data/building-and-running-a-recommendation-engine-at-any-scale/
 - [8] https://medium.com/@ericboam/i-decoded-the-spotify-recommendation-algorithm-heres-what-i-found-4b0f3654035b
- https://link.springer.com/article/10.1007/s11257-019-09231-w
- http://rejoiner.com/resources/amazon-recommendations-secret-selling-online/
- https://towardsdatascience.com/intro-to-recommender-system-collaborative-filtering-64a238194a26



