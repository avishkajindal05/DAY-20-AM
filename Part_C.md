Q1 — What is the difference between *args and **kwargs? When would you use each?
>
*args → multiple positional arguments (tuple)
**kwargs → multiple keyword arguments (dictionary)
Use *args when count unknown, **kwargs when named flexibility needed

Q2 (Coding) — Create a class Student:
● Attributes: name, marks
● Methods:
○ Calculate grade (A/B/C)
○ Display student details using __str__
>
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def grade(self):
        if self.marks >= 90:
            return "A"
        elif self.marks >= 70:
            return "B"
        else:
            return "C"

    def __str__(self):
        return f"Name: {self.name}, Marks: {self.marks}, Grade: {self.grade()}"


s1 = Student("Avi", 85)
print(s1)

Q3 — What are dunder methods in Python? Why are they important? Give 3 examples.
>
Special methods with __
Enable operator overloading & built-in behavior

Examples:
__init__
__add__
__str__