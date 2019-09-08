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
-----------------------------------------------------------------
Question 3
Find the name and grade of all students who are liked by more than one other student. 

Answer :  
select distinct h.name, h.grade
from highschooler h,
likes l1,
likes l2
where h.id=l1.id2
and h.id=l2.id2
and l1.id1<>l2.id1;
 
// Explanation : 2 instances of likes, one instance of highschooler ... like(id1,id2) -> id1 likes id2 ... that means our studentid should be at id2 and two instances of like should have different person that likes us! that's why adding condition as l1.id1<>l2.id1
---------------------------------------------------------------------
Question : 
Find all students who do not appear in the Likes table (as a student who likes or is liked) and return their names and grades. Sort by grade, then by name within each grade. 

Answer : 
select  name, grade
from highschooler 
where id not in (select l1.id1 from likes l1 union all select l2.id2 from likes l2)
order by grade, name;
---------------------------------------------------------------------------
Question :  
For every situation where student A likes student B, but we have no information about whom B likes (that is, B does not appear as an ID1 in the Likes table), return A and B's names and grades. 

Sample data 
Highschooler (ID)
100
200
300
400

Likes ( ID1, ID2 ) 
100 200
100 300
300 400

Answer :  
select h1.name A_name, 
       h1.grade A_grade,
       h2.name B_name, 
       h2.grade B_grade 
from likes l2, 
     highschooler h1 , 
     highschooler h2
where l2.id2 not in
                (select l1.id1
                    from likes l1)
and h1.id=l2.id1
and h2.id=l2.id2;

Explanation: first focus on creating two instances of likes table, then check that id2 from one instance should not be part of id1 from first instance!
-----------------------------------------------------------------------------------------------------
Question 
Find names and grades of students who only have friends in the same grade. Return the result sorted by grade, then by name within each grade. 

Answer 
SELECT name,grade
FROM Highschooler
WHERE ID not IN (
SELECT ID1
FROM Highschooler H1, Friend f, Highschooler H2
WHERE H1.ID=f.ID1 AND h2.ID=f.ID2 AND H1.grade<>h2.grade)
ORDER BY grade,name;

Explanation : it is asking for student with only friends from same grade so let us apply negation .. student should not belong to one that has friends from different grades
-------------------------------------------------------------------------------------------------------
Question 
What is the average number of friends per student? (Your result should be just one number.)

Answer
select avg(sub1.c1)
from
(select h.id, count(*) c1
from highschooler h, friend f
where h.id=f.id1
group by h.id)sub1;
--------------------------------------------------------------------------------
Question
Find the number of students who are either friends with Cassandra or are friends of friends of Cassandra. Do not count Cassandra, even though technically she is a friend of a friend.

Answer 
select count(*)
  FROM Friend f1, friend f2
  WHERE f1.ID1 = (
    SELECT ID
    FROM Highschooler
    WHERE name = 'Cassandra')
    and f1.id2=f2.id1;
------------------------------------------------------------------------------------------------ 
Question 
Find the name and grade of the student(s) with the greatest number of friends.

Answer
select name, grade from highschooler where id in
(select id111 from
    (select f.id1 id111, count(*) c1
        from highschooler h, friend f
        where h.id=f.id1
        group by f.id1
        having c1=(select max(c1) from (select f.id1 id111, count(*) c1
                                        from highschooler h, friend f
                                        where h.id=f.id1
                                        group by f.id1)
                    )
    ));
------------------------------------------------------------------------------------------------
Question
If two students A and B are friends, and A likes B but not vice-versa, remove the Likes tuple.

Answer
delete from likes where id1 in
(select l1.id1
from friend f1,
likes l1,
likes l2
where (f1.id1=l1.id1 and f1.id2=l1.id2)
and l1.id2 not in (select id1 from likes where id2=l1.id1));