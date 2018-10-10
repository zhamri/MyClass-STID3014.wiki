## NON-1NF TO 1NF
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

## Non-2NF to 2NF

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

