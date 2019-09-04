
Given Schema:
Movie ( mID, title, year, director ) 
English: There is a movie with ID number mID, a title, a release year, and a director. 

Reviewer ( rID, name ) 
English: The reviewer with ID number rID has a certain name. 

Rating ( rID, mID, stars, ratingDate ) 
English: The reviewer rID gave the movie mID a number of stars rating (1-5) on a certain ratingDate. 

Question 1: 
Return all reviewer names and movie names together in a single list, alphabetized. (Sorting by the first name of the reviewer and first word in the title is fine; no need for special processing on last names or removing "The".) 

Answer : 
select * from
(
select distinct name
from reviewer
union all
select distinct title
from movie)
order by name;
------------------------------------------------------------------------------------------------------------
Question 2:
Find the titles of all movies not reviewed by Chris Jackson. 

Answer:
select m.title
from movie m
where m.mid not in
(select ra.mid
from rating ra
where ra.rid =
(select r.rid
from reviewer r
where r.name='Chris Jackson'));
----------------------------------------------------------------------------------------------------------
Question 3:
For all pairs of reviewers such that both reviewers gave a rating to the same movie, return the names of both reviewers. Eliminate duplicates, don't pair reviewers with themselves, and include each pair only once. For each pair, return the names in the pair in alphabetical order. 

Answer:
select distinct r1.name, r2.name
from movie m,
reviewer r1,reviewer r2,
rating ra1,rating ra2
where r1.rid=ra1.rid and r2.rid=ra2.rid
and r1.rid<>r2.rid
and r1.name<r2.name
and m.mid=ra1.mid
and m.mid=ra2.mid;
----------------------------------------------------------------------------------------------------------------
Question 4 : List movie titles and average ratings, from highest-rated to lowest-rated. If two or more movies have the same average rating, list them in alphabetical order. 

Answer :  
select m.title, avg(ra.stars) a1
from
movie m, rating ra
where  m.mid=ra.mid
group by m.mid, m.title
order by a1 desc,m.title;
-------------------------------------------------------------------------------------------------------------
Question 5 : Find the movie(s) with the lowest average rating. Return the movie title(s) and average rating. (Hint: This query may be more difficult to write in SQLite than other systems; you might think of it as finding the lowest average rating and then choosing the movie(s) with that average rating.) 

Answer :  
select m.title, avg(ra.stars)
from movie m, rating ra
where m.mid=ra.mid
group by m.title
having avg(ra.stars) =(select min(sub1.avgr) from
                        (select avg(stars) avgr
                            from rating
                            group by mid 
                           )sub1);
--------------------------------------------------------------------------------------------------------------
Question 6 : Find the movie(s) with the highest average rating. Return the movie title(s) and average rating. (Hint: This query is more difficult to write in SQLite than other systems; you might think of it as finding the highest average rating and then choosing the movie(s) with that average rating.) 

Answer :  
select m.title,avg(ra.stars)
from movie m, rating ra
where m.mid=ra.mid
group by m.title
having avg(ra.stars)=
(select max(sub2.avrg) from
(select avg(stars) avrg
from rating
group by mid)sub2);
------------------------------------------------------------------------------------------------------------
Question 7 : Some directors directed more than one movie. For all such directors, return the titles of all movies directed by them, along with the director name. Sort by director name, then movie title. (As an extra challenge, try writing the query both with and without COUNT.) 

Answer :  
select m1.title, m1.director
from movie m1
where m1.director in
(select  m.director
from movie m
group by m.director
having count(m.mid)>1)
order by m1.director, m1.title;