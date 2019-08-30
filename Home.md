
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