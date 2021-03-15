Welcome to the vgupe2021 wiki!

# Groups
## Group 1

1. 14618, Huynh Nhut, Anh
2. 14637, Lam Xuan, Bach
3. 14466, Nguyen Lam Duy,Dat
4. 14342, Nguyen Tri, Dung
5. 14302, Le Truong, Duong
6. 14388, Tran Cong, Duy
7. 15355, Hoang Cao, Duy
8. 15382, Ly Quoc, Hao
9. 14328, Dang Ngan, Ha

## Group 2
1. 14923, Vuong Chi, Hieu
2. 14708, Pham Viet, Hoang
3. 15041, Vu Viet, Hoang
4. 14347, Tran Van, Hung
5. 14529, Nguyen Thanh, Huy
6. 14450, Pham Minh, Huy
7. 14337, Phan Cong, Huy
8. 15268, Ha Xuan, Huy
9. 14597, Nguyen Phan Yen, Ngan

## Group 3
1. 14279, Nguyen Duy, Khang
2. 14716, Nguyen Cao, Khiem
3. 14577, Le Anh, Khoa
4. 14321, Truong Minh, Khoa
5. 14261, Nguyen Ba, Le
6. 14472, Phan Nguyen, Long
7. 14742, Le Nguyen Phan, Long
8. 14422, Truong Hoang Phuong, Nhu

## Group 4
1. 14706, Le Duc, Nghia
2. 14939, Phuong Hong, Nguyen
3. 15018, Le Vinh, Nguyen
4. 14485, Tran Minh, Nguyen
5. 14689, Dinh Cong Duy, Nguyen
6. 14719, Nguyen Thuan, Phat
7. 14665, Tran Huu, Phuc
8. 14559, Deo Dang, Quang
9. 14852, Nguyen Vu Thuy, Trang

## Group 5
1. 14553, Ngo Minh, Thai
2. 14462, Ngo Quoc, Thai
3. 14352, Hoang Le Minh, Thong
4. 14350, Nguyen Huu, Thuan
5. 15449, Vo Huynh Minh, Tri
6. 14322, Nguyen Dang, Khoa
7. 14306, Vo Thanh Minh, Khoi
8. 14952, Le Hai, Yen

## Group 6
1. 15124, Tran Phan Phuc, Long
2. 13174, Phan Thai, Luan
3. 14117, Tran Duc Cao, Nguyen
4. 13886, Tran Trung, Quan
5. 16052, Nguyen Gia Kim, Thien
6. 14547, Chau Trac, Thinh
7. 13471, Dao Thien, Tuoc
8. 13872, Vu Duc, Hai
9. 13948, Nguyen Tien , Dat
10. 13298 Hoang Xuan , Bac	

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

