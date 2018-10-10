# NON-1NF TO 1NF
#### Let consider this arrangement of data:
#### CUSTOMER
| Customer_no | Name  | Phone_no           | Address        |
|-------------|-------|--------------------|----------------|
| 101         | Jones | 222-3333           | 123 4th St     |
| 102         | Smith | 333-2154           | 55 Main St     |
| 107         | Adams | 555-8888, 555-8889 | 3145 Euclid Ct |

>The Customer_no is likely to be unique, but the Phone_no for Adams is nonatomic. The data cell that contains the two phone numbers is said to contain a “repeating group”.

```
R(A, B, {C}, D) is not 1NF as {C} represents a repeating group.

Therefore,

R(A, B, {C}, D) will be decomposed into two tables:

R1(A, B, D) where the key is A and
R2(A,C) where the key is both A and C (a concatenated key)
```

#### The new populated tables will look like this:  
#### CUSTOMER1
| Customer_no | Name  | Address        |
|-------------|-------|----------------|
| 101         | Jones | 123 4th St     |
| 102         | Smith | 55 Main St     |
| 107         | Adams | 3145 Euclid Ct |

#### CUSTOMER2
| Customer_no | Phone_no           |
|-------------|--------------------|
| 101         | 222-3333           |
| 102         | 333-2154           |
| 107         | 555-8888           |
| 107         | 555-8889           |

>All data is now atomic in both tables, both tables are in 1NF. The primary key of the first table, Customer_no in CUSTOMER1, is referenced in the second table. Customer_no in CUSTOMER2 is called a foreign key as it references a primary key in another table. In CUSTOMER1, the key is Customer_no, which is unique and hence serves to identify a row. In CUSTOMER2, there is no one attribute that identifies a row; hence, the entire row is considered a primary key.

# Non-2NF to 2NF

#### Consider the following arrangement of data:
#### TAXI
| Cab_no | DateDriven | Driver | Color  |
|--------|------------|--------|--------|
| 101    | 2/4/2010   | Rich   | Yellow |
| 102    | 2/4/2010   | Gen    | Red    |
| 103    | 2/5/2010   | John   | Yellow |
| 102    | 2/5/2010   | Steph  | Red    |

>In terms of Functional Dependencies (FDs), the problem in our Non-2NF table is that the Color of cab depends on the Cab_no and not the DateDriven. The correct FDs in this table are as follows:

```
Cab_no, DateDriven --> Driver 
Cab_no --> Color
```

>You need only the Cab_no to identify the color. Since you have a concatenated key and you have an attribute in the table that is dependent on only part of the key, this is said to be a "Partial Dependency". Tables with Partial dependencies are said to be not in the second normal form. The second normal form (2NF) table has a primary key with no partial dependencies. For a table to not be in the 2NF, there has to be a concatenated key with some attribute not dependent on the whole key.

```
R(A,B,C,D), with the FDs AB --> C and A --> D.
```

>The relation is not in the 2NF because you have a partial dependency, A --> D, when AB is the key of the relation; attribute D depends on part of the key AB, not the whole key.

```
R(A,B,C,D) with FDs AB --> C and A --> D (non-2NF) will be decomposed into two relations:

R1(A,B,C) and R2(A,D) 

Both of which are in 2NF because all nonkey attributes depend only on the primary key.
```

#### The new populated tables will look like this: 
#### TAXI-1
| Cab_no | DateDriven | Driver | 
|--------|------------|--------|
| 101    | 2/4/2010   | Rich   |
| 102    | 2/4/2010   | Gen    |
| 103    | 2/5/2010   | John   | 
| 102    | 2/5/2010   | Steph  | 

#### TAXI-2
| Cab_no | Color  |
|--------|--------|
| 101    | Yellow |
| 102    | Red    |
| 103    | Yellow |

# 2NF to 3NF

#### Consider the following arrangement of data:
#### EMPLOYEE
| Empno | Name    | SkillID | SkillDesc        |
|-------|---------|---------|------------------|
| 101   | Adams   | Prog    | Programmer       |
| 102   | Baker   | Brick   | Bricklayer       |
| 103   | Charles | PR      | Public Relations |
| 107   | Davis   | Prog    | Programmer       |

>Is this table in 1NF and 2NF? Yes, it is. It contains all atomic attributes, and there are no concatenated keys and hence no chance of partial dependencies. Yet, there is still a problem here. For SkillID = Prog, we have a SkillDesc = Programmer. Again, we have redundancy in the database.

```
The problem is that the SkillDesc is functionally dependent on SkillID and not Empno. The corrected FDs should be: 

Empno --> Name, SkillID
and
SkillID --> SkillDesc 

or

R(A,B,C,D) with FDs:

A --> BC, C --> D
```

>This situation is called a transitive dependency as A --> C and C --> D. The third normal form (3NF) demands that you have no transitive dependencies like this.

#### The populated tables will look like this:
#### EMPLOYEE
| Empno | Name    | SkillID | 
|-------|---------|---------|
| 101   | Adams   | Prog    | 
| 102   | Baker   | Brick   | 
| 103   | Charles | PR      | 
| 107   | Davis   | Prog    | 

#### SKILL
| SkillID | SkillDesc        |
|---------|------------------|
| Prog    | Programmer       |
| Brick   | Bricklayer       |
| PR      | Public Relations |

>These two tables represent a database in 3NF. The redundancy is now gone. If you want to change a SkillDesc, you make one change. If you want to delete an employee, you do not lose the SkillID-SkillDesc, and if you want to insert a new SkillID with no employee yet defined, you can do so. The anomalies are gone.

# THE BOYCE CODD NORMAL FORM (BCNF)
>There is one situation for which 3NF may not be “quite.good.enough.” 

>Suppose you had a relation with three attributes, R(A, B, C). Suppose further that AB --> C, but add the FD, C --> B. The relation with its primary key would be R(A, B, C); it is in 3NF because there are no partial dependencies and no transitive dependencies of the type D --> E, E --> F. But, there is still a slight problem. There is that odd transitive FD, C --> B; hence, there will be redundancy and anomalies.

#### Consider the following arrangement of data:
#### FOOTBALL
| Player  | Team    | Coach   |
|---------|---------|---------|
| Walsh   | Tigers  | Adams   |
| Smith   | Pirates | Baker   |
| Walsh   | Spiders | Davis   |
| Smith   | Tigers  | Edwards |
| Philips | Pirates | Baker   |

>Player, Team --> Coach. Note that Player does not --> Team, Team does not --> Coach. On the other hand, Coach --> Team. While this data is in 3NF, you have redundancy because Coach --> Team.

#### The populated tables will look like this:
#### PC
| Player  | Coach   |
|---------|---------|
| Walsh   | Adams   |
| Smith   | Baker   |
| Walsh   | Davis   |
| Smith   | Edwards |
| Philips | Baker   |

#### CT
| Coach   | Team    |
|---------|---------|
| Adams   | Tigers  |
| Baker   | Pirates |
| Davis   | Spiders |
| Edwards | Tigers  |

>In the PC table, both attributes are a concatenated key (Player, Coach --> Player, Coach). Since there can be no partial or transitive dependencies, PC is in 3NF and BCNF. CT is also in 3NF and BCNF (Coach --> Team). The decomposition problem is that we lost the FD: Player, Team --> Coach. The original table can be reconstructed by joining PC and CT on Coach, but the BCNF version allows updates with no redundancy, whereas the original FOOTBALL table does not.

>BCNF is a little more complicated than the 1NF, 2NF, and 3NF. In the first three normal forms, there is no issue regarding whether the decomposition is a “good idea.” All databases should be reduced to at least 3NF. In a non-BCNF situation, if the occurrence of anomaly-producing redundancy is low, then it may well be better just to leave the tables as is—in 3NF but not BCNF. If the redundancy is pervasive, then normalization to BCNF may be in order. One option that is never acceptable is to keep both versions because that is total redundancy.