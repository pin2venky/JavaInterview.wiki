Welcome to the JavaInterview wiki!

Amazon
* How will you analyse Out of memory exceptions in your application?
* How will you analyse Deadlock in your application?
* Write a custom unchecked exception.
* Write a program that will cause StackOverflowException.

## Core Java Concurrency Collections Examples

- [Guide to java.util.concurrent.BlockingQueue](http://tutorials.jenkov.com/java-util-concurrent/blockingqueue.html)
> 
- [Guide to java.util.concurrent.BlockingQueue](http://www.baeldung.com/java-blocking-queue)
- [A Guide to ConcurrentMap](http://www.baeldung.com/java-concurrent-map)
- [Guide to PriorityBlockingQueue in Java](http://www.baeldung.com/java-priority-blocking-queue)
- [Avoiding the ConcurrentModificationException in Java](http://www.baeldung.com/java-concurrentmodificationexception)
- [Custom Thread Pools In Java 8 Parallel Streams](http://www.baeldung.com/java-8-parallel-streams-custom-threadpool)
- [Guide to DelayQueue](http://www.baeldung.com/java-delay-queue)
- [A Guide to Java SynchronousQueue](http://www.baeldung.com/java-synchronous-queue)
- [Guide to the Java TransferQueue](http://www.baeldung.com/java-transfer-queue)
- [Guide to the ConcurrentSkipListMap](http://www.baeldung.com/java-concurrent-skip-list-map)
- [Guide to CopyOnWriteArrayList](http://www.baeldung.com/java-copy-on-write-arraylist)
- 



https://www.webucator.com/tutorial/advanced-oracle-sql-queries/using-subqueries.cfm
http://www.srikanthtechnologies.com/oracle/dec9/hrqueries.html
https://www.webucator.com/tutorial/advanced-oracle-sql-queries/using-subqueries.cfm

https://livesql.oracle.com/apex/f?p=590:1:100562369723442::NO:::
```sql
SELECT * 
FROM hr.employees e1 
WHERE e1.salary = (
	SELECT max(salary) 
	FROM hr.employees e2 
	WHERE e1.department_id = e2.department_id
);

select department_id, max(salary) from hr.employees group by department_id;


select max(salary) from hr.employees where salary < (select max(salary) from hr.employees);
select * from hr.employees order by salary desc;

select * from hr.employees e1 where 3 = 
(select count( distinct salary) from hr.employees e2 where e2.salary >= e1.salary);

select avg(salary) from hr.employees;

select department_id, avg(salary) from hr.employees group by department_id;

select department_id, avg(salary) from hr.employees group by department_id
having avg(salary) > (select avg(salary) from hr.employees);

--Display a count of employees whose salary is greater than the average salary of all employees.



select count(*) from hr.employees where salary > (select avg(salary) from hr.employees); 

--
-- Lowest paid employee.
--
SELECT *
FROM hr.employees
WHERE salary = (SELECT min(salary)
	FROM hr.employees
);

--
-- Departments where the average 
-- salary is less than the average for all employees.
--
SELECT department_name, avg(salary)
FROM hr.emp_details_view
GROUP BY department_name
HAVING avg(salary) < (SELECT avg(salary) 
	FROM hr.employees
);

--
-- Lowest paid employee for each department.
--
SELECT *
FROM hr.employees e1
WHERE e1.salary = (SELECT min(salary)
	FROM hr.employees e2
	WHERE e1.department_id = e2.department_id
);

SELECT department_id, min(salary)
FROM hr.employees 
GROUP BY department_id;

select department_name from hr.departments where department_id = 
(SELECT e.department_id
FROM hr.employees e
JOIN hr.departments d
ON d.department_id = e.department_id
GROUP BY e.department_id);

--Get the department names whose avg salary is less than the avg salary of all the employees
select department_name from hr.departments where department_id in (
select department_id from hr.employees group by department_id
having avg(salary) < (select avg(salary) from hr.employees));

select e.department_id
from hr.employees e JOIN hr.departments d
ON e.department_id = d.department_id
group by e.department_id
having avg(e.salary) < (select avg(salary) from hr.employees);

SELECT first_name, last_name, department_name
FROM hr.employees e    
LEFT OUTER JOIN hr.departments d ON d.department_id = e.department_id
WHERE e.employee_id = 178;



```