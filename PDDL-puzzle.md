
Puzzle
=======================
Document
---
### **Example 1**
* 실행 방법
  * solver가 있는 곳으로 이동 후 './solver명 -o domain파일명 -f problem파일명 -n 3 -onlybestfirst' 형식으로 명령문을 실행시킨다.
<pre><code> ./lpg-td-1.0 -0 5puzzle_wyj2_domain.pddl -f 5puzzle_wyj2_problem.pddl -n 3 -onlybestfirst</code></pre>
* 실행 결과<br>
![pddl](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/output1.PNG)<br>
초기 상태에서 목표 상태로 가는데 최적의 경우의 수가 21, 22, 23, 24를 각각 좌측으로 한 칸씩 이동하는 경우라는 것은 쉽게 유추할 수 있다.<br>
실제로 solver를 사용한 경우를 보면 실행 결과가 4번으로 일치하는 것을 알 수 있다.

<br><br>

### **Example 2**
* 실행 방법
  * solver가 있는 곳으로 이동 후 './solver명 -o domain파일명 -f problem파일명 -n 3 -onlybestfirst' 형식으로 명령문을 실행시킨다.
<pre><code> ./lpg-td-1.0 -0 5puzzle2_wyj2_domain.pddl -f 5puzzle2_wyj2_problem.pddl -n 3 -onlybestfirst</code></pre>
* 실행 결과<br>
![pddl](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/output2.PNG)<br>

초기 상태에서 목표 상태로 가는데 최적의 경우의 수는 4->9->14->19->18->13->12->17->22->23->24로 총 11번이다. <br>
이 값을 solver를 사용한 경우를 보면 실행 결과가 11번으로 일치하는 것을 알 수 있다.

---------------------------
Code
----
domain : [domain1](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/5puzzle_wyj2_domain.pddl) <br>
problem : [problem1](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/5puzzle_wyj2_problem.pddl) <br>
domain : [domain2](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/5puzzle2_wyj2_domain.pddl) <br>
problem : [problem2](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/5puzzle2_wyj2_problem.pddl) <br>
solver : [solver](https://github.com/hi-choi/AiPlanningBasic/blob/main/puzzle/lpg-td-1.0) <br>

Note
----

[Previous Document](https://github.com/hi-choi/AiPlanningBasic/wiki)