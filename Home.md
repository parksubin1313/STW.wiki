***
# Share the worry

![로고](https://user-images.githubusercontent.com/94924853/145967427-f871700f-4ff6-47e6-b090-26e37d9ee4e0.png)

**Share the worry** is the application developed in Android studio.<br><br>
It is a **_Graduation Project of department of Software of Gachon university._**<br>
***
# Description

* Motivation

The rate of depression in their 20s is rising sharply. So we investigated the causes of depression among young people in their 20s. According to experts, the main reason is that stress caused by social factors such as employment difficulties is concentrated on young people. In particular, in the case of people in their 20s, they could see that they were worried that they were falling behind due to comparison, evaluation, and trauma of failure with others.

* Our goal

**Share the worry** is the application that help people in their 20s who live with a lot of worries to gain the will and confidence to solve their own problems.<br><br>

* Functions

1. The Bad Memory Eraser (나쁜 기억 지우개)
2. Diary (personal / shared)
3. Chatbot

***
# The Bad Memory Eraser (나쁜 기억 지우개)
<br><br>
![KakaoTalk_20211214_182451437](https://user-images.githubusercontent.com/94924853/145970540-31c77f50-1800-4c21-ab9f-49ac483f2ac8.jpg)<br><br><br>

**The Bad Memory Eraser** makes the user look at the situation objectively.
If Users send their bad memories, It displays a random Good message. And Users are notified by push message at the day user set and have two choices. When the user selects ‘보관하기’, it is stored in the archive. 

* Background

**Bad memory eraser** is a function based on **'자신과 거리두기'**, a psychological technique that allows users to objectively look at situations they are worried about. Distancing yourself is a technique that reduces anxiety and stress by objectively looking at the situation that has plagued you from a third party's point of view.

* Implementation

   * Firebase : server & database
   * Web crawling : 'Naver wise saying' crawling and convert dataframe to the excel file.

***
# Diary
![image](https://user-images.githubusercontent.com/94924853/145975927-e1431716-aae3-4425-96d4-0f7b290e0c8e.png)
**Diary** helps users improve their self-esteem to get out of depression and find ways to solve their problems.
The diary will be divided into a **personal diary** and a **shared diary**. A personal diary is a place to record your day, and in the case of a shared diary, the host creates a shared diary of the topic he wants. In that way, users can participate in a shared diary with the same concerns as themselves through search and share their concerns with others.

* Background

In a study related to actual self-esteem, as a result of writing a diary every day, self-esteem and psychological well-being increased. In order to maximize this effect, you need to be able to write steadily. And it turns out that the best thing for it is the diary. As such, we are seeing the expected effect of sharing concerns with people with similar concerns, deviating from comparison with others, solving concerns, and enhancing users' self-esteem through self-expression writing.<br>
(*Reference : https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002501144)

* Implementation

We have built a web server. The web server created APIs made of FLASK in EC2 through DOCKER files, created DOCKER images, used them as containers, distributed them, and made HTTP requests in Android studios to communicate with the server.  MySQL of AWS RDS was used as a database.<br>
(*Our Server github repository : https://github.com/jaehyuck521/STW-server/wiki)

***
# Chatbot
![image](https://user-images.githubusercontent.com/94924853/145977578-6dea6bf7-a8a3-4cc5-97b2-b92141afdff4.png)
**Chatbot** provide the user with someone to share their concerns with.
During the user and chatbot talk, if the emotion analysis model detect depressing and bad emotions during the user's utterance, the pop-up will work on its own, and when the user finishes the conversation, it will ask whether to save the chatbot's conversation in his personal diary and automatically save it.

* Background

We have prepared a chatbot function for those who do not have an acquaintance to share their concerns with, and those who are reluctant to share their concerns with them. According to a psychiatrist, there are three principles for consolation. The chatbot utterance part of the dataset we used includes them , so we expect the effect of sympathizing with and comforting the user's words appropriately for the situation.<br>
(*Reference : http://www.psychiatricnews.net/news/articleView.html?idxno=9111)

* Implementation

We let the chatbot model learned based on Tensorflow and saved the model. We will upload this model to the ec2 server and link Android studios. 
The emotion classification model to automatically operate with bad memories in the chatbot was taught with a dataset containing 30,000 utterances and emotions. The learning was conducted using GRU. We set standards for various emotions and divided them, and we learned the model by dividing the general emotions that would be sent to the bad memory eraser by 0 and not by 1.<br>
(*Our chatbot github repository : https://github.com/jaehyuck521/Graduation-Project-chatbot-/wiki)

***
# Project Video

https://www.youtube.com/watch?v=QR5NV588M4I

***
# Member Information

- 장재혁 jjwjjw215@gmail.com
- 박수빈 wlqkr23@gachon.ac.kr
- 백현정 hmuy913@gachon.ac.kr

