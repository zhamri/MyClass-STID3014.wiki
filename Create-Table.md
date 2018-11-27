## Create Table

```sql
CREATE TABLE Student (
    StudentID int NOT NULL,
    Name varchar(255) NOT NULL,
    Address varchar(255),
    State varchar(20),
    Email varchar(30),
    Phone varchar(30),
    Program varchar(3),
    Code varchar(8),
    Session varchar(4),
    PRIMARY KEY (StudentID)
);
```
## Insert a Record

```sql
INSERT INTO student (studentid, name, session, program, state, email, phone, code)
VALUES ('222007', 'Zhamri Che Ani', 'A181', 'U5A', 'Kedah', 'zhamri@uum.edu.my', '019-5222007', 'STIX3912');
```