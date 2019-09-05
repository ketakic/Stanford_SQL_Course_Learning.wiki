Schema
/*Movie ( mID, title, year, director ) 
English: There is a movie with ID number mID, a title, a release year, and a director. 

Reviewer ( rID, name ) 
English: The reviewer with ID number rID has a certain name. 

Rating ( rID, mID, stars, ratingDate ) */
---------------------------------------------------------------------------
Question 1
Insert 5-star ratings by James Cameron for all movies in the database. Leave the review date as NULL. 

Answer
insert into rating(rid,mid,stars)
select 207,mid,5 from movie;
----------------------------------------------------------------------------------