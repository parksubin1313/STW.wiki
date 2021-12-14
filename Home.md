***
# Share the worry

![로고](https://user-images.githubusercontent.com/94924853/145967427-f871700f-4ff6-47e6-b090-26e37d9ee4e0.png)

**Share the worry** is the application developed in Android studio.<br><br>
It is a **_Graduation Project of department of Software of Gachon university._**<br>
***
# Description

**Share the worry** is the applicatoin that help people in their 20s who live with a lot of worries to gain the will and confidence to solve their own problems.<br><br>
We have three fuctions, the bad memory eraser(나쁜 기억 지우개), Diary and Chatbot.<br><br>
***
# The Bad Memory Eraser (나쁜 기억 지우개)

![KakaoTalk_20211214_182451437](https://user-images.githubusercontent.com/94924853/145970540-31c77f50-1800-4c21-ab9f-49ac483f2ac8.jpg)

**The Bad Memory Eraser** makes the user look at the situation objectively.
If Users send their bad memories, It displays a random Good message. And Users are notified by push message at the day user set and have two choices. When the user selects ‘보관하기’, it is stored in the archive. 

* Backgroud

**Bad memory eraser** is a function based on **'자신과 거리두기'**, a psychological technique that allows users to objectively look at situations they are worried about. Distancing yourself is a technique that reduces anxiety and stress by objectively looking at the situation that has plagued you from a third party's point of view.

* Implementation

   * Firebase : server & database
   * Web crawling : 'Naver wise saying' crawling and convert dataframe to the excel file.

***
# Diary

![image](https://user-images.githubusercontent.com/94924853/145975927-e1431716-aae3-4425-96d4-0f7b290e0c8e.png)

**Diary** helps users improve their self-esteem to get out of depression and find ways to solve their problems.
The diary will be divided into a **personal diary** and a **shared diary**. A personal diary is a place to record your day, and in the case of a shared diary, the host creates a shared diary of the topic he wants. In that way, users can participate in a shared diary with the same concerns as themselves through search and share their concerns with others.

* Backgroud

In a study related to actual self-esteem, as a result of writing a diary every day, self-esteem and psychological well-being increased. In order to maximize this effect, you need to be able to write steadily. And it turns out that the best thing for it is the diary. As such, we are seeing the expected effect of sharing concerns with people with similar concerns, deviating from comparison with others, solving concerns, and enhancing users' self-esteem through self-expression writing.
(*Reference : https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002501144)

* Implementation

We have built a web server. The web server created APIs made of FLASK in EC2 through DOCKER files, created DOCKER images, used them as containers, distributed them, and made HTTP requests in Android studios to communicate with the server.  MySQL of AWS RDS was used as a database.

***
# Chatbot

![image](https://user-images.githubusercontent.com/94924853/145975927-e1431716-aae3-4425-96d4-0f7b290e0c8e.png)

**Diary** helps users improve their self-esteem to get out of depression and find ways to solve their problems.
The diary will be divided into a **personal diary** and a **shared diary**. A personal diary is a place to record your day, and in the case of a shared diary, the host creates a shared diary of the topic he wants. In that way, users can participate in a shared diary with the same concerns as themselves through search and share their concerns with others.

* Backgroud

In a study related to actual self-esteem, as a result of writing a diary every day, self-esteem and psychological well-being increased. In order to maximize this effect, you need to be able to write steadily. And it turns out that the best thing for it is the diary. As such, we are seeing the expected effect of sharing concerns with people with similar concerns, deviating from comparison with others, solving concerns, and enhancing users' self-esteem through self-expression writing.
(*Reference : https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART002501144)

* Implementation

We have built a web server. The web server created APIs made of FLASK in EC2 through DOCKER files, created DOCKER images, used them as containers, distributed them, and made HTTP requests in Android studios to communicate with the server.  MySQL of AWS RDS was used as a database.

***
# Member Information

- 장재혁 jjwjjw215@gmail.com
- 박수빈 wlqkr23@gachon.ac.kr
- 백현정 hmuy913@gachon.ac.kr

