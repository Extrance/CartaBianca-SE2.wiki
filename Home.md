<h1>EXAMS CONTROL SYSTEM</h1>

<h3>Welcome to the CartaBianca-SE2 wiki!<h3>

<h4>Partecipanti:</h4>
Andrea Balasso<br>
Jari Sciampi<br>
Francesco Giacomazzi<br>
Francesco Bonomi<br>

Heroku<br>
https://cartabiancase2-automatic.herokuapp.com

Apiary<br>
https://se2proj.docs.apiary.io/

<h3>Concept</h3>
Project for the SE2 uniTn course<br>
Develop a system for manage exams submission and review<br>
The main categories that we identified are: users, exams, groups (classrooms), tasks (exercises)<br>

<h4>/user</h4>
Page with the list of all users, possible to open the single page of a user through the link on every user's badge number, or by searching /user/{id}

<h4>/user/{id}</h4>
Page of the specific user, so far there are the basic informations, but it should be possible to the user to see votes and comments that he received (necessary to implement a login method

<h4>/exam</h4>
Page with the list of all exams, possible to open the single page of an exam through the link on every exam's name, or by searching /exam/{id}

<h4>/exam/{id}</h4>
Page of the specific exam, possible to open the specific exercises of an exam

<h4>/group</h4>
Page with the list of all groups, possible to open the single page of a group through the link on every group's id, or by searching /group/{id}

<h4>/group/{id}</h4>
Page of the specific group, so far it's possible to see the list of the components of the group and the exams that the group have to do

<h4>/task</h4>
Page with the list of all tasks, possible to open the single page of a task through the link on every task's name, or by searching /task/{id}, also possible to add tasks

<h4>/task/{id}</h4>
Page of the specific task, where the user can answer the question and submit the answer. Methods to be implemented

<h3>Methods</h3>
We choose to develop the following methods for each resource<br>
<h4>GET /</h4>
Main page of the website
<h4>GET /users/</h4>
In this page it's displayed the list of all users, and anyone can log in or sign up
<h4>POST /users/</h4>
This method allows the user to sing up in the website
<h4>GET /users/:id</h4>
In this page it's displayed the page of a specific user, what is shown depends on whether who is using the website is logged or not and, if he's logged, whether the page belongs to him or not
<h4>POST /users/:id</h4>
With this method an user can unsubscribe from the website and delete his account
<h4>POST /lin/</h4>
This method allows the user to log in, providing his correct matricola (id) and password (chosen when first signed up
<h4>POST /slog/</h4>
This method allows the user to log off
