## Database Normalization
### What Is Database Normalization?
Database normalization is a process used for data modelling or database creation, where you organise your data and tables so it can be added and updated efficiently.

### What is Anomaly?
An anomaly is where there is an issue in the data that is not meant to be there. This can happen if a database is not normalised.

* __Insert Anomaly__  
An insert anomaly happens when we try to insert a record into this table without knowing all the data we need to know.

* __Update Anomaly__  
An update anomaly happens when we want to update data, and we update some of the data but not other data.

* __Delete Anomaly__  
A delete anomaly occurs when we want to delete data from the table, but we end up deleting more than what we intended.

### What Are The Normal Forms?
The process of normalization involves applying rules to a set of data. Each of these rules transform the data to a certain structure, called a normal form.

#### 0. Unnormalized Form (UNF)
>A table that contains one or more repeating groups.

#### 1. First Normal Form (1NF)
>A relation in which the intersection of each row and column contains one and only one value.

>This can be done after removing repeating group.

#### 2. Second Normal Form (2NF)
>A relation that is in First Normal Form and every non-primary-key attribute is fully functionally dependent on the primary key.

>This can be done after removing partial dependencies.

#### 3. Third Normal Form (3NF)
>A relation that is in First and Second Normal Form and in which no non-primary-key attribute is transitively dependent on the primary
key.

>This can be done after removing transitive dependencies.

---
## YouTube Videos
### By Studytonight 
1. [Basic Concept of Database Normalization](https://www.youtube.com/watch?v=xoTyrdT9SZI&index=1&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3)
1. [First Normal Form (1NF)](https://www.youtube.com/watch?v=mUtAPbb1ECM&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3&index=2)
1. [Second Normal Form (2NF)](https://www.youtube.com/watch?v=R7UblSu4744&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3&index=3)
1. [Third Normal Form (3NF)](https://www.youtube.com/watch?v=aAx_JoEDXQA&index=4&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3)
1. [Boyce-Codd Normal Form (BCNF)](https://www.youtube.com/watch?v=NNjUhvvwOrk&index=5&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3)
1. [4th Normal Form (4NF)](https://www.youtube.com/watch?v=OTCuykFHBeA&list=PLLGlmW7jT-nTr1ory9o2MgsOmmx2w8FB3&index=6)
>[Goto Website - Normalization of Database](https://www.studytonight.com/dbms/database-normalization.php)

### By Bruce Fulton
1. [1NF - Normalization Plain and Simple](https://www.youtube.com/watch?v=70nyAehrrSY&list=PLp6RmVZ_cuyRSXNMmUOJ-u3bVs-NbxcZu&index=1)
1. [2NF - Normalization Plain and Simple](https://www.youtube.com/watch?v=zc7ucOoj0pg&index=2&list=PLp6RmVZ_cuyRSXNMmUOJ-u3bVs-NbxcZu)
1. [3NF - Normalization Plain and Simple](https://www.youtube.com/watch?v=JLwcWQA7mP8&index=3&list=PLp6RmVZ_cuyRSXNMmUOJ-u3bVs-NbxcZu)
1. [4NF - Normalization Plain and Simple](https://www.youtube.com/watch?v=15rpI3W8mdI&list=PLp6RmVZ_cuyRSXNMmUOJ-u3bVs-NbxcZu&index=4)

## Notes on websites:
1. [Wikipedia - Database Normalization](https://en.wikipedia.org/wiki/Database_normalization)
1. [What is Normalization? 1NF, 2NF, 3NF & BCNF with Examples](https://www.guru99.com/database-normalization.html)
1. [Database Normalization Basics](https://www.lifewire.com/database-normalization-basics-1019735)
1. [Database Normalization: A Step-By-Step-Guide With Examples](https://www.databasestar.com/database-normalization/)
1. [Database Normalization](https://www.tutorialride.com/dbms/database-normalization.htm)
1. [Database normalization Rules](https://www.w3schools.in/dbms/database-normalization/)