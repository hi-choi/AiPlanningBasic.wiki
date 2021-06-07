
FACT
=======================
Document
---
### 실행 결과
![swi-prolog](https://github.com/hi-choi/AiPlanningBasic/blob/main/img/ex1.PNG)<br>

### 해설<br>
swi-prolog에 mia, jody, yolanda가 여성이라는 정보와 jody가 기타를 연주한다는 정보를 Tell해 준다. 이후, swi-prolog에 사용자가 Ask를 하면 swi-prolog가 학습한
내용에 따라 질문에 대한 답을 준다.
위의 그림을 보면 mia와 jessy가 여성인지에 대해 묻고 있다. 그리고 swi-prolog는 mia는 여성이지만 jessy는 여성이 아니라는 답변을 하였다. 이는 mia가
여성이라는 정보는 swi-prolog에 tell의 과정을 통해 학습되어 있는 정보지만 jessy라는 사람에 대한 정보는 학습되어 있지 않기 때문에 jessy라는 이름이 real-world에서 여성의 이름으로 쓰이더라도 swi-prolog는 이를 알 방법이 없기 때문에 false를 출력하게 된다.
jody와 yolanda가 기타를 연주하는가에 대한 Ask도 마찬가지이다. 기타 연주를
하고 있는 사람은 jody 뿐이므로 jody만 true를 출력하게 된다.

---------------------------
Code
----
[ex1](https://github.com/hi-choi/AiPlanningBasic/blob/main/ex1.pl) <br>


Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)