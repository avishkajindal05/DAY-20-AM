Prompt: Explain Python dunder methods with examples for beginners and include a custom class implementation
LLM: Chatgpt
Output:
Dunder (double underscore) methods in Python—also called **magic methods**—are special methods that let you define how your objects behave with built-in operations (like `+`, `len()`, printing, comparisons, etc.).

They are always written as:

```python
__methodname__
```

---

# 🔹 Why Dunder Methods Matter

They enable **operator overloading** and **custom object behavior**, so your classes behave like built-in types.

---

# 🔹 Common Dunder Methods (Beginner-Friendly)

## 1. `__init__` → Constructor

Called when an object is created.

```python
class Person:
    def __init__(self, name):
        self.name = name

p = Person("Avi")
print(p.name)  # Avi
```

---

## 2. `__str__` → Human-readable string

Used by `print()`.

```python
class Person:
    def __init__(self, name):
        self.name = name
    
    def __str__(self):
        return f"Person: {self.name}"

p = Person("Avi")
print(p)  # Person: Avi
```

---

## 3. `__repr__` → Developer representation

Used for debugging.

```python
def __repr__(self):
    return f"Person('{self.name}')"
```

---

## 4. `__len__` → Length of object

```python
class MyList:
    def __init__(self, items):
        self.items = items
    
    def __len__(self):
        return len(self.items)

obj = MyList([1, 2, 3])
print(len(obj))  # 3
```

---

## 5. `__add__` → `+` operator

```python
class Number:
    def __init__(self, value):
        self.value = value
    
    def __add__(self, other):
        return Number(self.value + other.value)

a = Number(5)
b = Number(3)

c = a + b
print(c.value)  # 8
```

---

## 6. `__eq__` → `==` comparison

```python
def __eq__(self, other):
    return self.value == other.value
```

---

## 7. `__getitem__` → Indexing (`obj[i]`)

```python
class MyList:
    def __init__(self, items):
        self.items = items
    
    def __getitem__(self, index):
        return self.items[index]

obj = MyList([10, 20, 30])
print(obj[1])  # 20
```

---

# 🔹 Full Custom Class Example (Important 🚀)

Let’s build a **Vector class** that behaves like a real mathematical vector.

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    # String representation
    def __str__(self):
        return f"Vector({self.x}, {self.y})"

    # Debug representation
    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    # Addition: v1 + v2
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    # Equality check
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    # Length (magnitude)
    def __len__(self):
        return int((self.x**2 + self.y**2) ** 0.5)

    # Indexing: v[0], v[1]
    def __getitem__(self, index):
        return (self.x, self.y)[index]
```

---

## 🔹 Using the Class

```python
v1 = Vector(3, 4)
v2 = Vector(1, 2)

print(v1)             # Vector(3, 4)
print(v1 + v2)        # Vector(4, 6)
print(v1 == v2)       # False
print(len(v1))        # 5
print(v1[0])          # 3
```

---

# 🔹 How Python Internally Uses Dunder Methods

| Operation  | Internally Calls   |
| ---------- | ------------------ |
| `a + b`    | `a.__add__(b)`     |
| `len(a)`   | `a.__len__()`      |
| `print(a)` | `a.__str__()`      |
| `a == b`   | `a.__eq__(b)`      |
| `a[i]`     | `a.__getitem__(i)` |

---

# 🔹 Key Takeaways

* Dunder methods define **object behavior**
* They enable **custom data types**
* Python automatically calls them behind the scenes
* Essential for writing **clean, Pythonic OOP code**

---

If you want, I can next:

* Give **interview-level tricky questions on dunder methods**
* Show **real-world use cases (NumPy, Pandas style behavior)**
* Or help you build a **complete custom container class like list/dict**


Are the examples correct?
> Yes
Is the class implementation working?
> Yes