## Create Table

```sql
CREATE TABLE Student (
    Id varchar(10) NOT NULL,
    Name varchar(255) NOT NULL,
    Address varchar(255),
    State varchar(20),
    Email varchar(30) UNIQUE,
    Phone varchar(30) UNIQUE,
    Program varchar(3),
    Code varchar(8),
    Session varchar(4),
    PRIMARY KEY (Id)
);

CREATE TABLE Supervisor (
    Id varchar(10) NOT NULL,
    Name varchar(255) NOT NULL,
    Email varchar(30) UNIQUE,
    Phone varchar(30) UNIQUE,
    School varchar(5),
    Room varchar(10),
    PRIMARY KEY (Id)
);

CREATE TABLE Supervision (
    StudentId varchar(10) NOT NULL,
    SupervisorId varchar(10) NOT NULL,
    UNIQUE (StudentId, SupervisorId),
    FOREIGN KEY (StudentId) REFERENCES Student(Id),
    FOREIGN KEY (SupervisorId) REFERENCES Supervisor(Id)
);
```
## Insert Records

```sql
INSERT INTO student (id, name, session, program, state, email, phone, code)
VALUES ('222007', 'Fikri', 'A181', 'U5A', 'Kedah', 'fikri@gmail.com', '011-4222000', 'STIX3912');
INSERT INTO student (id, name, email, phone)
VALUES ('222008', 'Muqri', 'muqri@gmail.com', '011-4222088');
INSERT INTO student (id, name, email, phone, code)
VALUES ('222009', 'Zikri', 'zikri@gmail.com', '011-4222055', 'STIX3912');

INSERT INTO supervisor
VALUES ('0001', 'Zhamri Che Ani', 'zhamri@uum.edu.my', '019-5222007', 'SOC', '2007');
INSERT INTO supervisor
VALUES ('0002', 'Norida Darus', 'norida@uum.edu.my', '019-5222222', 'SOC', '2022');
INSERT INTO supervisor
VALUES ('0003', 'Abdul Razak Rahmat', 'razak@uum.edu.my', '019-5222333', 'SOC', '2033');

INSERT INTO supervision VALUES ('222007', '0001');
INSERT INTO supervision VALUES ('222008', '0002');
INSERT INTO supervision VALUES ('222009', '0001');
```