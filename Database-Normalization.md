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

#### First Normal Form (1NF)
>A table is not in first normal form if it is keeping multiple values for a piece of information.

>If a table is not in first normal form, remove the multivalued information from the table. Create a new table with that information and the primary key of the original table.

#### Second Normal Form (2NF)
> A table is in second normal form if it is in first normal form AND we need ALL the fields in the key to determine the values of the non–key fields.

>If a table is not in second normal form, remove those non–key fields that are not dependent on the whole of the primary key. Create another table with these fields and the part of the primary key on which they do depend.

#### Third Normal Form (3NF)
>A table is in third normal form if it is in second normal form AND no non–key fields depend on a field(s) that is not the primary key.

>If a table is not in third normal form, remove the non–key fields that are de- pendent on a field(s) that is not the primary key. Create another table with this field(s) and the field on which it does depend.

##### simple quotation
>"A table is based on the key, the whole key, and nothing but the key"

Just remembering this simple quotation can help you ensure all your tables are normalized to third normal form.

#### Boyce–Codd Normal Form (BCNF)
>A table is in Boyce–Codd normal form if every determinant could be a primary key.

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