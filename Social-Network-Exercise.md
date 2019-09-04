Schema  
Highschooler ( ID, name, grade ) 
English: There is a high school student with unique ID and a given first name in a certain grade. 

Friend ( ID1, ID2 ) 
English: The student with ID1 is friends with the student with ID2. Friendship is mutual, so if (123, 456) is in the Friend table, so is (456, 123). 

Likes ( ID1, ID2 ) 
English: The student with ID1 likes the student with ID2. Liking someone is not necessarily mutual, so if (123, 456) is in the Likes table, there is no guarantee that (456, 123) is also present. 
--------------------------------------------------------------------------------------------------------
Question1 
Find the names of all students who are friends with someone named Gabriel. 

Answer : 
select name from highschooler where id in
(select f.id2
from highschooler h, friend f
where h.id=f.id1
and h.name='Gabriel');
---------------------------------------------------------------------------------
Question 2  
For every student who likes someone 2 or more grades younger than themselves, return that student's name and grade, and the name and grade of the student they like. 

Answer :  
select distinct h1.name, h1.grade,h2.name, h2.grade
from highschooler h1, highschooler h2, likes l
where (h1.grade-2) >= (h2.grade)
and 
h1.id=l.id1
and h2.id=l.id2;
