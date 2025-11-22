1. Virtual ENV Creation

- python3 -m venv venv
- . venv/bin/activate


- pip install jupyter
- jupyter notebook


<!-- 
EMP --> emp_id, emp_name, salay, department_id
DEP. -> department_id, department_name

1. Departmentwise avg salary. --- department_name, avg_salary

join --> 

select emp_name, department, 
from dep d
join emp e
on d.dept_id - e.dept_id


req   acce
1.     2
2.     3
1.     3
3.     4



select  req as id from table
union 
select  acce as id from table



1.   1
1.   3
3.   6
4.   7
5.   3
5.   3
null null
null 9 -->




"""

Git and GITHUB NOTES:

1. Login to github.com
2. Create One repository

# Commands

1. git init    -- initliaze git workspace folder 
2. git status  -- Checks files and tells which files are not yet pushed to github

3. git add <file_name>. -- staged area
4. git rm --cached <file_name_to_unstage>
5. git commit -m "simple python programme"


6. git branch -M main
7. git remote add origin https://github.com/ommore1523/SPCJOB.git

8. git push origin main


Untracked : files which are not yet pushed to githun at single time
modified : files which are availble in github but modified in your workspace area
"""