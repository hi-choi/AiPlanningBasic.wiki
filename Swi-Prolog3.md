
Variable
=======================
Document
---
### 실행 결과
![swi-prolog](https://github.com/hi-choi/AiPlanningBasic/blob/main/img/ex3.PNG)<br>

### 해설<br>
현재, swi-prolog에 2개의 룰이 학습되어 있다. Vincent와 butch가 기타를
연주하는 가에 대해 물으면 vincent는 false, butch는 true라는 답을 얻을 수 있다. 
vincent의 경우 첫번째 룰에 따르면 vincent가 기타를 연주하는 경우는 vincent가
음악을 듣고 있으면서 vincent가 행복할 때이다. 2개의 조건이 모두 참인
경우에만 기타를 연주한다. vincent가 행복하다는 것은 swi-prolog에 학습된
팩트를 통해 알 수 있다. 하지만 vincent가 음악을 듣고 있는지에 대한 정보는
얻을 수 없기 때문에 두 개의 조건 중 하나만 True 이므로 False ⋀ True 는 False 
이므로 False라는 결과를 얻을 수 있다.
butch의 경우 butch가 기타를 연주하는 경우는 butch가 행복하거나 butch가
음악을 듣고 있을 때이다. 2개의 조건 중 하나만 참이면 기타를 연주한다. 
Butch가 행복하다는 정보는 얻을 수 없어 거짓이지만 butch가 음악을 듣는다는
것은 학습된 팩트를 통해 알 수 있다. 그러므로 둘 중 하나가 True이므로 False ∨
True는 True이므로 True라는 결과를 얻을 수 있다

---------------------------
Code
----
[ex3](https://github.com/hi-choi/AiPlanningBasic/blob/main/ex3.pl) <br>


Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)