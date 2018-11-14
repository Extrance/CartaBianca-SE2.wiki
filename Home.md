<h1>EXAMS CONTROL SYSTEM</h1>

<h3>Welcome to the CartaBianca-SE2 wiki!<h3>

Partecipanti:<br>
Andrea Balasso<br>
Jari Sciampi<br>
Francesco Giacomazzi<br>
Francesco Bonomi<br>

Heroku<br>
https://hellow-se2.herokuapp.com

Apiary<br>
https://se2proj.docs.apiary.io/

<h3>Concept</h3>
Project for the SE2 uniTn course<br>
Develop a system for manage exams submission and review<br>
The main categories that we identified are: users, exams, groups (classrooms), tasks (exercises)<br>

<h3>/user</h3>
Page with the list of all users, possible to open the single page of a user through the link on every user's badge number, or by searching /user/{id}

<h3>/user/{id}</h3>
Page of the specific user, so far there are the basic informations, but it should be possible to the user to see votes and comments that he received (necessary to implement a login method

<h3>/exam</h3>
Page with the list of all exams, possible to open the single page of an exam through the link on every exam's name, or by searching /exam/{id}

<h3>/exam/{id}</h3>
Page of the specific exam, possible to open the specific exercises of an exam

<h3>/group</h3>
Page with the list of all groups, possible to open the single page of a group through the link on every group's id, or by searching /group/{id}

<h3>/group/{id}</h3>
Page of the specific group, so far it's possible to see the list of the components of the group and the exams that the group have to do

<h3>/task</h3>
Page with the list of all tasks, possible to open the single page of a task through the link on every task's name, or by searching /task/{id}, also possible to add tasks

<h3>/task/{id}</h3>
Page of the specific task, where the user can answer the question and submit the answer. Methods to be implemented