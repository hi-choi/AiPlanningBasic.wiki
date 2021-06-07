
FACT and Rule
=======================
Document
---
### 실행 결과
![swi-prolog](https://github.com/hi-choi/AiPlanningBasic/blob/main/img/ex2.PNG)<br>

### 해설<br>
현재, swi-prolog에 2개의 팩트와 3개의 룰이 학습되어 있다. Yolanda와
mia가 기타를 연주하는가에 대해 물어보면 모두 true라는 결과가 출력된다.Yolanda의 경우 yolanda가 행복하다는 팩트를 통해 yolanda가 행복할 때 음악을
듣는다는 정보를 listens2Music(Yolanda) : - happy(yolanda). 라는 룰을 통해 추론할
수 있다. 그리고 이렇게 추론된 정보를 가지고 playsAirGuitar(yolanda):-
listens2Music(yolanda). 라는 룰을 통해 yolanda가 행복할 때 음악을 듣고 음악을
들을 때 기타를 연주한다는 정보를 추론해낼 수 있다.
Yolanda의 경우 yolanda가 행복하다는 팩트를 통해 yolanda가 행복할 때 음악을
듣는다는 정보를 listens2Music(Yolanda) : - happy(yolanda). 라는 룰을 통해 추론할
수 있다. 그리고 이렇게 추론된 정보를 가지고 playsAirGuitar(yolanda):-
listens2Music(yolanda). 라는 룰을 통해 yolanda가 행복할 때 음악을 듣고 음악을
들을 때 기타를 연주한다는 정보를 추론해낼 수 있다.

---------------------------
Code
----
[ex2](https://github.com/hi-choi/AiPlanningBasic/blob/main/ex2.pl) <br>


Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)