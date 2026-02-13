# OOPS Concepts in Python

## 📌 Project Description
This project demonstrates the core concepts of Object-Oriented Programming (OOPS) in Python.  
It includes examples of Class, Object, Encapsulation, Inheritance, Polymorphism, and Abstraction.

---

## 🎯 Objective
The main objective of this project is to understand and implement OOPS concepts using Python programming language.

---

## 🛠 Technologies Used
- Python 3.x
- OOPS Concepts
- GitHub

---

## 📚 OOPS Concepts Covered

### 1️⃣ Class and Object
A class is a blueprint for creating objects.  
An object is an instance of a class.

### 2️⃣ Encapsulation
Wrapping data and methods into a single unit (class).

### 3️⃣ Inheritance
One class inherits properties and methods from another class.

### 4️⃣ Polymorphism
Same method name behaves differently in different classes.

### 5️⃣ Abstraction
Hiding internal details and showing only essential features.

---

## 💻 Example Code

```python
class Parent:
    def show(self):
        print("This is Parent class")

class Child(Parent):
    def show(self):
        print("This is Child class")

obj = Child()
obj.show()
