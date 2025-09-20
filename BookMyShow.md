### Problem Statement

Bookmyshow is a ticketing platform where you can book tickets for a movie show. The image attached represents that for a given theatre we can see the next 7 dates. As one chooses the date, we get list of all shows running in that theatre along with the show timings.

P1 - As part of this assignment, we need to list down all the entities, their attributes and the table structures for the scenario mentioned in the previous slide. You also need to write the SQL queries required to create these tables along with few sample entries. Ensure the tables follow 1NF, 2NF, 3NF and BCNF rules.

P2 - Write a query to list down all the shows on a given date at a given theatre along with their respective show timings.



**P1**:
#### Assumptions.
- lets say we have Theatre PVR Nxus
- each day there are multiple movies which will be screaned.
- each movies will have different show times in different screens.
- as of now each movie will be screened in single screen. not on multiple screen.

#### Entities:
* Theatre.
* Movies
* ShowsTime


**Theatre Entity**:
* theatre_id
* theatre_name
* city
* address
* num_of_screens

**Movie Entity**
* movie_id
* movie_name
* movie_length
* language
* movie_type

**ShowsTime**
* show_id
* movie_id
* theatre_id
* show_date
* show_time

Create Table Queries

```
-- THEATRE TABLE
CREATE TABLE theatre (
    theatre_id INT PRIMARY KEY,
    theatre_name VARCHAR(100) NOT NULL,
    city VARCHAR(50) NOT NULL,
    num_of_screens INT NOT NULL,
    address VARCHAR(255)
);

-- MOVIE TABLE
CREATE TABLE movie (
    movie_id INT PRIMARY KEY,
    movie_name VARCHAR(100) NOT NULL,
    movie_length INT,   -- store as minutes
    language VARCHAR(30),
    movie_type VARCHAR(30)
);

-- SHOWTIME TABLE
CREATE TABLE showtime (
    show_id INT PRIMARY KEY,
    theatre_id INT,
    movie_id INT,
    show_date DATE,
    show_time TIME,
    FOREIGN KEY (theatre_id) REFERENCES theatre(theatre_id),
    FOREIGN KEY (movie_id) REFERENCES movie(movie_id)
);

```

Insert Values to table

```
-- -- THEATRE
INSERT INTO theatre VALUES
(1, 'PVR Koramangala', 'Bengaluru', 2, '80 Feet Road, Koramangala'),
(2, 'INOX Phoenix Mall', 'Mumbai', 4, 'Lower Parel, Phoenix Mall'),
(3, 'Cinepolis Forum', 'Hyderabad', 3, 'Forum Sujana Mall, Kukatpally');

-- -- MOVIES
INSERT INTO movie VALUES
(101, 'Jawan', 165, 'Hindi', 'Action'),
(102, 'Oppenheimer', 180, 'English', 'Thriller'),
(103, 'KGF Chapter 2', 168, 'Kannada', 'Action'),
(104, 'RRR', 175, 'Telugu', 'Drama');

-- -- SHOWTIMES (with date + time)
INSERT INTO showtime VALUES
(1001, 1, 101, '2025-09-21', '12:30:00'),
(1002, 1, 102, '2025-09-21', '18:45:00'),
(1003, 2, 103, '2025-09-21', '15:00:00'),
(1004, 3, 104, '2025-09-21', '21:15:00');

```

Display the table values

```
SELECT * FROM theatre;
```
| theatre_id | theatre_name      | city      | num_of_screens | address                       |
|------------|-------------------|-----------|----------------|-------------------------------|
| 1          | PVR Koramangala   | Bengaluru | 2              | 80 Feet Road, Koramangala     |
| 2          | INOX Phoenix Mall | Mumbai    | 4              | Lower Parel, Phoenix Mall     |
| 3          | Cinepolis Forum   | Hyderabad | 3              | Forum Sujana Mall, Kukatpally |


```
SELECT * FROM movie;
```

| movie_id | movie_name    | movie_length | language | movie_type |
|----------|---------------|--------------|----------|------------|
| 101      | Jawan         | 165          | Hindi    | Action     |
| 102      | Oppenheimer   | 180          | English  | Thriller   |
| 103      | KGF Chapter 2 | 168          | Kannada  | Action     |
| 104      | RRR           | 175          | Telugu   | Drama      |


```
SELECT * FROM showtime;
```

| show_id | theatre_id | movie_id | show_date  | show_time |
|---------|------------|----------|------------|-----------|
| 1001    | 1          | 101      | 2025-09-21 | 12:30:00  |
| 1002    | 1          | 102      | 2025-09-21 | 18:45:00  |
| 1003    | 2          | 103      | 2025-09-21 | 15:00:00  |
| 1004    | 3          | 104      | 2025-09-21 | 21:15:00  |



**P2**

```
-- P2 - Write a query to list down all the 
-- shows on a given date at a given theatre along with their respective show timings.
-- for theatre 1 and date x display all the movies and its show times

SELECT m.movie_name, s.show_time
FROM showtime s
JOIN movie m ON s.movie_id = m.movie_id
JOIN theatre t ON s.theatre_id = t.theatre_id
WHERE t.theatre_name = 'PVR Koramangala' AND s.show_date = '2025-09-21'
ORDER BY s.show_time;
```

| movie_name  | show_time |
|------------|-----------|
| Jawan       | 12:30:00  |
| Oppenheimer | 18:45:00  |



[Here is the execution link](https://onecompiler.com/mysql/43xacrsy4)