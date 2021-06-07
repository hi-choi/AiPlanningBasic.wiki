
Conditional Statement 2
=======================
Document
---
### 실행 결과
![swi-prolog](https://github.com/hi-choi/AiPlanningBasic/blob/main/img/ex5.PNG)<br>

### 해설<br>
질투가 발생하는 조건이 서로 다른 사람이 같은 사람을 사랑할 때이므로
vincent의 질투 대상은 vincent가 사랑하는 mia를 사랑하는 marsellus이다. 
그런데 출력 결과를 보면 marsellus 뿐만 아니라 Vincent 본인도 출력이 된다. 
이는 자기 자신을 제외한다는 조건을 추가하지 않았기 때문이다. 질문의 주체를 Marsellus로 바꾸어도 질투의 대상으로 vincent와 자기자신이
추론된다. 비슷하게 pumpkin의 질투의 대상을 물어보면 pumpkin이 좋아하는
honey_bunny를 동시에 좋아하는 이가 없으므로 pumpkin 본인만 출력된다

---------------------------
Code
----
[ex5](https://github.com/hi-choi/AiPlanningBasic/blob/main/ex5.pl) <br>


Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)