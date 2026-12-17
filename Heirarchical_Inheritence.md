# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self, name, age):
        self.name, self.age = name, age


class Employee(Details):
    pass


class Patient(Details):
    pass


employee = Employee(input("Employee name: "), int(input("Age: ")))
patient = Patient(input("Patient name: "), int(input("Age: ")))

print("Employee:", employee.name, employee.age)
print("Patient:", patient.name, patient.age)
```
## Sample Output
```
Employee name: Ravi
Age: 30
Patient name: Meena
Age: 25
Employee: Ravi 30
Patient: Meena 25
```
## Result

Thus the python was successfully executed.
