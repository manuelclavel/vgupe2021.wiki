Welcome to the vgupe2021 wiki!

# Groups
## Group 1
1. 14388, Tran Cong,  Duy (front-end)
2. 14466, Nguyen Lam Duy,  Dat (front-end)
3. 14553, Ngo Minh, Thai (front-end)
4. 14618, Huynh Nhut, Anh (back-end, application)
5. 14328, Dang Ngan, Ha (back-end, application)
6. 14462, Ngo Quoc, Thai (back-end, application)
7. 14302, Le Truong, Duong (back-end, database)
8. 14637, Lam Xuan, Bach (back-end, database)
9. 15355, Hoang Cao, Duy (team leader)


## Group 2
1. 14708, Phạm Việt, Hoàng (team leader)
2. 14923, Vương Chí, Hiếu
3. 15041, Vũ Việt, Hoàng
4. 14347, Trần Văn, Hưng
5. 14450, Phạm Minh, Huy
6. 14337, Phan Công, Huy
7. 15268, Hà Xuân, Huy
8. 14597, Nguyễn Phan Yến, Ngân
9. 14322, Nguyễn Đăng, Khoa

## Group 3-4
1. 14321, Truong Minh, Khoa
2. 14261, Nguyen Ba, Le
3. 14472, Phan Nguyen, Long (team leader)
4. 14742, Le Nguyen Phan, Long
5. 14422, Truong Hoang Phuong, Nhu
6. 14939, Phuong Hong, Nguyen
7. 15018, Le Vinh, Nguyen
8. 14719, Nguyen Thuan, Phat
9. 14852, Nguyen Vu Thuy, Trang
10. Tran Huu, Phuc
11. 14952, Le Hai, Yen 

## Group 5
1. 
3. 14350, Nguyen Huu, Thuan
4. 14322, Nguyen Dang, Khoa
6. 14952, Le Hai, Yen

## Group 6
1. 15124, Tran Phan Phuc, Long
2. 13886, Tran Trung, Quan
3. 16052, Nguyen Gia Kim, Thien
4. 14547, Chau Trac, Thinh (team leader)
5. 13471, Dao Thien, Tuoc
6. 13872, Vu Duc, Hai
7. 13948, Nguyen Tien , Dat
8. 13298 Hoang Xuan , Bac	
9. 14306, Vo Thanh Minh, Khoi


# Data constraints (15/3/2021)

- A class has a code. The code should be unique. A class has also a size [the number of students in the "class"]							
- A module has a code and a name. The code should be unique. The name can be "duplicated" [e.g., "Calculus"]							
- A program has a code [e.g., "CSE"] and a name [e.g., "Computer Sciece"]. The code should be unique.							
- A faculty has a code and a name. The code should be unique.							
- A lecturer has a code and a name. The code should be unique. 							
- A semester has a code. The code should be unique.							
- An academic year has a code. The code should be unique.							
- A questionnaire is filled for exactly one class and exactly one lecturer.							
							
							
- In each academic year, a faculty may or may not exist.							
- In each academic year, a program is offered by at most one faculty. (A program many not be offered in some academic years)							
- In each academic year, a module is offered by at most one program. (A module may not be offered in a program in some academic years)							
- A class belongs to exactly one module. A class is offered in exactly one semester. A class has any number of lecturers.	
- A semester belongs to exactly one academic year.						

# Homework 1 (due: 17/3/2021)
- Create a database satisfying the above data constraints.
- Implement a stored procedure 
GetTotalClassesSize(academic_year, semester, faculty, program, module, lecturer, class). It should 
return the SUM of the "sizes" of all the classes of the given lecturer, for the given module, in the given program, of the given faculty, in the given semester, for the given academic year. If the value of an argument is "NULL",  it means that the corresponding "filter" is not used.

