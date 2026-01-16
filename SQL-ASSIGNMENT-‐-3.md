**1. Write a query to display employee names and their department names.**

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/73712e07-3311-424f-a682-046796221340" />

**2. Display employee name, job title, and department name for all employees.**

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/7200ae0b-3d35-41aa-8c73-6277a816ea8a" />

**3. List all employees who do not belong to any department.**

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/0ef8456e-1c1e-40fb-9424-a98019dc4235" />

**4. Write a query to show department names along with the city they are located in.**

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/ad4bdf39-22fc-418f-847e-a4f0d62d5610" />

**5. Display employee name, manager name, and department name.**

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/484809aa-3c3d-42aa-9f4e-f17b373e51ae" />

**6. List all employees who work in the same department as their manager.**

Select e.first_name || ' ' || e.last_name "Same department as Manager" from employees e, employees m where m.employee_id = e.manager_id and m.department_id = e.department_id;

<img width="1897" height="956" alt="image" src="https://github.com/user-attachments/assets/93f72663-bf28-4509-b537-9cfe52f36baf" />

**7. Show employees whose salary is greater than their manager’s salary.**

<img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/c12539f9-e74e-4767-9549-a97125bd851b" />

**8. Display department name and the number of employees in each department.**

Select d.department_name, count(e.employee_id) "number" from departments d inner join employees e on d.department_id = e.department_id group by d.department_name order by count(e.employee_id);

<img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/ed18a52a-6e18-44c8-8cac-9804579ffe1d" />


**9. Write a query to show employees and their job grades based on salary range
(assume job grades table exists or simulate using CASE).**

**10. List all departments, including those with no employees.**


**11. Display employees hired after their manager was hired.**

Select e.first_name || ' ' || e.last_name "Hired after Manager" from employees e, employees m where m.employee_id = e.manager_id and m.hire_date < e.hire_date;

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/1fac235f-d31e-4c4d-8655-c9f6195a7e1d" />

**12. Show employee name, department name, country name, and region name.**

Select e.first_name || ' ' || e.last_name name, d.department_name, l.city, l.state_province from employees e, departments d, locations l where e.department_id = d.department_id and d.location_id = l.location_id;

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/e15293b8-c829-465c-ba68-86d30af2ec23" />


**13. Write a query to find employees working in the ‘Sales’ department along with their
location.**

Select e.first_name || ' ' || e.last_name names, l.city, l.state_province from employees e inner join departments d on e.department_id = d.department_id inner join locations l on l.location_id = d.location_id where d.department_name like 'Sales';

<img width="900" height="400" alt="image" src="https://github.com/user-attachments/assets/0dd8e7e0-6d9f-441a-a4a6-faeae52ceacc" />


**14. List employees whose department is located in the same city as their manager’s
department.**


**15. Display department name, average salary, and maximum salary in each
department.**

Select d.department_name, avg(e.salary), max(e.salary) from employees e inner join departments d on e.department_id = d.department_id group by d.department_name;

<img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/553bce0a-4ce2-4037-9d20-0b4e5d7ed429" />


**16. Write a query to show employees who do not have a manager.**

Select first_name || ' ' || last_name name from employees where manager_id is null;

<img width="700" height="75" alt="image" src="https://github.com/user-attachments/assets/cbe4b9a3-7a24-43d8-9b00-3cae3819ee4b" />


**17. Display job title and total salary paid for each job role.**

Select job_id, sum(salary) from employees group by job_id;

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/83cd0e4c-30be-4211-9158-19e2bbe004d2" />


**18. List employees working in departments located in the United States.**

Select e.first_name || ' ' || e.last_name "United states working" from employees e, departments d, locations l, countries c where e.department_id = d.department_id and d.location_id = l.location_id and l.country_id=c.country_id and lower(c.country_name) like 'united states%';

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/dc71ff47-2bc3-4615-b780-a481683dd13f" />


**19. Write a query to display employees and their previous job history (use JOB_HISTORY
table).**

Select e.employee_id, e.first_name || ' ' || e.last_name name, j.start_date, j.end_date, j.job_id, j.department_id from employees e left outer join job_history j on e.employee_id = j.employee_id;

<img width="900" height="200" alt="image" src="https://github.com/user-attachments/assets/a3e42fbe-0be3-4f1a-a48b-d4495c22556b" />

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/525733af-5588-4220-b518-d40e6604cd34" />


**20. Display employees who changed jobs within the same department.**

Select e.employee_id, e.first_name || ' ' || e.last_name "Changed their job" from employees e inner join job_history j on e.employee_id = j.employee_id where e.department_id=j.department_id and e.job_id != j.job_id;

<img width="900" height="100" alt="image" src="https://github.com/user-attachments/assets/7f858aee-c36d-4697-adc0-8bd132416823" />












