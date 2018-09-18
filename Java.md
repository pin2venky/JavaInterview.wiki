Welcome to the JavaInterview wiki!
Java features
Amazon
* How will you analyse Out of memory exceptions in your application?
* How will you analyse Deadlock in your application?
* Write a custom unchecked exception.
* Write a program that will cause StackOverflowException.

Here I am sending some more questions based on couple of interviews happened today.

Please go thru them.

 https://blogs.oracle.com/sql/how-to-find-and-delete-duplicate-rows-with-sql

Basic properties of OOPS concepts.

when you go for anstract class and when you go for interfaces?

Have u used Generics?  where they used and how they can be used?

have you used in your project.

String immutable questions

String Constant Pool

S1 = ":abc"

S2 = "abc"

 

compare the strings what is the output true or false.

S3 = new string ("abc")  -- Heap

Compare these strings

 

overload equal method.

overloading.

 

override

with comparator logic. how you can compare the objects or classes.

write code for comparing two objects.

 

hashcode API?

 

I have class A, implements interace I

B extends A.

define a collecton which should be capable of holding A, B and I.

 

SQL server.

difference between the Oracle and MS SQL.

How to Otimizing the SQL query performance.?

 

How do you approach to identify a SQL query is consuming more time?

 

Any Experiennce in Backup and recovery.

experience in writing Stored procedures.

 

 

how u test the code?

unit testing of your code?  Junit drivers.

Exposure towards to EJB.

 

SQL question:

user table and address table

give me list of users who stay at particular address.

 

user table which contains 1000 records

questions on getting max valued records and some more sql questions on sorting the table based on a cloumn.

 

 

 

if you have experience on REST APIs, questions on REST APIs.

Authentication and Authorization requirements?

Spring frame work questions..

EJB questions.. if you have expereince on EJB

questions on concurrency.. multithreaded class whcih has defined at class level.

multithreading handling at collections,

(synchronization key usage)

Synchronization at the class level.

Check your hands on skills in JAVA.. like writing string and collection based code.
Differences of Oracle SQL and MS SQL in terms of setup, tools and query language.
Some practical situations.. like how you attack a issue or problem.. what kind of information is required to work on issue.. Generally in a product company we expect logs/traces.. so customer will be expecting this kind of response.
He may be asking about your last two projects experience.  You explain with technical details..  just be soft spoking.. tell whatever you have done earlier.. no tension.. just be free..  if you don’t know anything.. say don’t know..
He may also ask questions on what process you have followed in previous projects..  Agile or waterfall model..
There may be questions on processes.. if it is agile..  questions on sprints process..etc.
How do you call the public API and debug.
Expect some questions on your experience, for e.g If you have told restful services implementation.Then questions like,  what is the input for restful service. what method was used for the REST ful web services.
what is your experience in terms of understanding SQL.
How to get data from two tables.
In Java, How you do handle exceptional handling..
In Java, Custom exception, extending.
what is the style of solving the issues, How much you explore in net to identify the problem.
Customer may ask questions on EJBs, APachMQ and Spring Beans if u have knowledge on these.
 Also,

Go thru some basic SQL queries..   so that you can answer if any SQL query questions are asked.

Refer this video.

https://www.youtube.com/watch?v=fvPddKyHxpQ&list=PL6n9fhu94yhXcztdLO7i6mdyaegC8CJwR

 

FYI..

This short video implements Apache MQ

https://www.youtube.com/watch?v=PGVw72DQMng
--------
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