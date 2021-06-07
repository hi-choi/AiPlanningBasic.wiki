
Conditional Statement 1
=======================
Document
---
### 실행 결과
![swi-prolog](https://github.com/hi-choi/AiPlanningBasic/blob/main/img/ex4.PNG)<br>

### 해설<br>
Mia를 사랑하는 사람이 누구인지 추론할 때 변수를 사용해야한다. 변수 X를
사용해 mia를 사랑하는 사람이 누구인지 질문하면 vincent와 marsellus가 mia를
사랑한다는 결과를 얻을 수 있다. 이는 loves(Vincent, mia).와 loves(marcellus,
mia).를 사용해 추론한 결과이다. 비슷하게 pumpkin을 사랑하는 Y는 무엇인가에 대해 물어본다면 loves(pumpkin, 
honey_bunny).를 통해 Y=honey_bunny라는 결과를 추론해낼 수 있다.

---------------------------
Code
----
[ex4](https://github.com/hi-choi/AiPlanningBasic/blob/main/ex4.pl) <br>


Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)