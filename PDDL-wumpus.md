
Wumpus
=======================
Document
---
### **Example**
* 실행 방법
  * solver가 있는 곳으로 이동 후 './solver명 -o domain파일명 -f problem파일명' 형식으로 명령문을 실행시킨다.
<pre><code> ./lpg-td-1.0 -0 wumpus_domain.pddl -f wumpus_problem.pddl</code></pre>
* 실행 결과<br>
  * Initial State<br>
![pddl](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/initial_state.PNG)<br>
  * Goal State<br>
![pddl](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/step.PNG)<br>
![pddl](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/goal_state.PNG)<br>

* Error 발생 시
install 명령어로 flex, bison을 설치해줄 것
<pre><code> sudo apt install flex</code></pre>
<pre><code> sudo apt install bison</code></pre>

---------------------------
Code
----
domain : [domain](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/wumpus_domain.pddl) <br>
problem : [problem](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/wumpus_problem.pddl) <br>
solver : [solver](https://github.com/hi-choi/AiPlanningBasic/blob/main/wumpus/ff) <br>

Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)