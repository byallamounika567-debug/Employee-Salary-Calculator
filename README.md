# Employee Salary Calculator

print("===== EMPLOYEE SALARY CALCULATOR =====")

# Get Employee Details
emp_id = input("Enter Employee ID: ")
name = input("Enter Employee Name: ")
department = input("Enter Department: ")

# Get Salary Details
basic_salary = float(input("Enter Basic Salary: "))

hra = basic_salary * 0.20
da = basic_salary * 0.10
ta = basic_salary * 0.05

# Calculate Allowances
total_allowances = hra + da + ta

# Calculate Deductions
pf = basic_salary * 0.12
tax = basic_salary * 0.05

total_deductions = pf + tax

# Calculate Net Salary
gross_salary = basic_salary + total_allowances
net_salary = gross_salary - total_deductions

# Display Salary Slip
print("\n========== SALARY SLIP ==========")

print("Employee ID:", emp_id)
print("Employee Name:", name)
print("Department:", department)

print("--------------------------------")
print("Basic Salary:", basic_salary)
print("HRA:", hra)
print("DA:", da)
print("TA:", ta)

print("--------------------------------")
print("Gross Salary:", gross_salary)
print("PF Deduction:", pf)
print("Tax Deduction:", tax)

print("--------------------------------")
print("Total Deductions:", total_deductions)
print("Net Salary:", net_salary)

print("================================")
print("Salary Calculated Successfully!")
