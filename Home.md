Welcome to the vgupe2021 wiki!

# Groups
## Group 1

1. Huynh Nhut, Anh
2. Lam Xuan, Bach
3. Nguyen Lam Duy,Dat
4. Nguyen Tri, Dung
5. Le Truong, Duong
6. Tran Cong, Duy
7. Hoan Cao, Duy
8. Ly Quoc, Hao
9. Dang Ngan, Ha

## Group 2
1. Vuong Chi, Hieu
2. Pham Viet, Hoang
3. Vu Viet, Hoang
4. Tran Van, Hung
5. Nguyen Thanh, Huy
6. Pham Minh, Huy
7. Phan Cong, Huy
8. Ha Xuan, Huy
9. Nguyen Phan Yen, Ngan

## Group 3
1. Nguyen Duy, Khang
2. Nguyen Cao, Khiem
3. Le Anh, Khoa
4. Truong Minh, Khoa
5. Nguyen Ba, Le
6. Phan Nguyen, Long
7. Le Nguyen Phan, Long
8. Truong Hoang Phuong, Nhu

## Group 4
1. Le Duc, Nghia
2. Phuong Hong, Nguyen
3. Le Vinh, Nguyen
4. Tran Minh, Nguyen
5. Dinh Cong Duy, Nguyen
6. Nguyen Thuan, Phat
7. Tran Huu, Phuc
8. Deo Dang, Quang
9. Nguyen Vu Thuy, Trang

## Group 5
1. Ngo Minh, Thai
2. Ngo Quoc, Thai
3. Nguyen Duc Huu, Thien
4. Hoang Le Minh, Thong
5. Nguyen Huu, Thuan
6. Vo Huynh Minh, Tri
7. Nguyen Dang, Khoa
8. Vo Thanh Minh, Khoi
9. Le Hai, Yen

## Group 6
1. Tran Phan Phuc, Long
2. Phan Thai, Luan
3. Tran Duc Cao, Nguyen
4. Tran Trung, Quan
5. Nguyen Gia Kim, Thien
6. Chau Trac, Thinh
7. Dao Thien, Tuoc
8. Vu Duc, Hai
9. Nguyen Tien , Dat
10. Hoang Xuan , Bac	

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

# Homework 1 (due: 17/3/2021)
- Create a database satisfying the above data constraints.
- Implement a stored procedure 
GetTotalClassesSize(academic_year, semester, faculty, program, module, lecturer, class). It should 
return the SUM of the "sizes" of all the classes of the given lecturer, for the given module, in the given program, of the given faculty, in the given semester, for the given academic year. If the value of an argument is "NULL",  it means that the corresponding "filter" is not used.

