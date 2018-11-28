## SQL View

```sql
CREATE VIEW Supervision_Info AS
SELECT student.id, student.name AS Student_Name, supervisor.name Supervisor_Name
FROM student
INNER JOIN supervision
ON student.id = supervision.studentId
INNER JOIN supervisor
ON supervisor.id = supervision.supervisorId
ORDER BY student.name;
```