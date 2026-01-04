<div align="center">

# 🐍 Python OOP Mastery

### *Your Complete Guide to Object-Oriented Programming in Python*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-Concepts-orange?style=for-the-badge)
![Learning](https://img.shields.io/badge/Status-Learning-success?style=for-the-badge)

---

</div>

## 📚 **What's Inside?**

This repository contains **hands-on examples** demonstrating the four pillars of Object-Oriented Programming, plus practical applications. Each file is a self-contained lesson designed to build your Python OOP expertise from the ground up.

<div align="center">

```mermaid
graph LR
    A[🎯 Classes & Objects] --> B[🔧 Attributes & Methods]
    B --> C[🧬 Inheritance]
    C --> D[🎭 Polymorphism]
    D --> E[🔒 Abstraction & Encapsulation]
    E --> F[🏦 Real-World Application]
    
    style A fill:#667eea,stroke:#764ba2,stroke-width:2px,color:#fff
    style B fill:#f093fb,stroke:#f5576c,stroke-width:2px,color:#fff
    style C fill:#4facfe,stroke:#00f2fe,stroke-width:2px,color:#fff
    style D fill:#43e97b,stroke:#38f9d7,stroke-width:2px,color:#fff
    style E fill:#fa709a,stroke:#fee140,stroke-width:2px,color:#fff
    style F fill:#30cfd0,stroke:#330867,stroke-width:2px,color:#fff
```

</div>

---

## 🎯 **Core Concepts**

### 1️⃣ Classes & Objects
**File:** [classesAndObjects.py](file:///Users/bhavik/Desktop/coding/2%20python/classesAndObjects.py)

> **Learn:** The foundation of OOP - creating blueprints (classes) and instances (objects)

```python
# Create your first class and modify attributes dynamically
class Employee:
    name = "Ben"
```

**Key Takeaway:** Understanding how to define classes and instantiate objects

---

### 2️⃣ Attributes & Methods
**File:** [attributesAndMethods.py](file:///Users/bhavik/Desktop/coding/2%20python/attributesAndMethods.py)

> **Learn:** Class vs instance attributes, static methods, and managing collections

```python
# Manage a precious stone collection with automatic size limiting
@staticmethod
def displayPreciousStones():
    # Display all stones in the collection
```

**Key Takeaway:** Working with class-level data and static methods for utility functions

---

### 3️⃣ Inheritance
**File:** [inheritance.py](file:///Users/bhavik/Desktop/coding/2%20python/inheritance.py)

> **Learn:** Code reusability through parent-child class relationships

```python
class Chair(Furniture):
    def __init__(self):
        super().__init__()  # Inherit from parent class
```

**Key Takeaway:** Extending base classes and using `super()` to access parent functionality

---

### 4️⃣ Polymorphism
**File:** [polymorphism.py](file:///Users/bhavik/Desktop/coding/2%20python/polymorphism.py)

> **Learn:** Operator overloading and method flexibility

```python
def __pow__(squareOne, squareTwo):
    # Custom behavior for the ** operator
    return squareOne.side ** squareTwo.side
```

**Key Takeaway:** Customizing built-in operators for your classes

---

### 5️⃣ Abstraction & Encapsulation
**File:** [abstractionAndEncapsulation.py](file:///Users/bhavik/Desktop/coding/2%20python/abstractionAndEncapsulation.py)

> **Learn:** Hiding complexity and protecting data integrity

```python
# Car rental system with encapsulated pricing logic
def calculateFare(self, typeOfCar, numberOfDays):
    return self.carFare[typeOfCar] * numberOfDays
```

**Key Takeaway:** Building clean interfaces while hiding implementation details

---

## 🏦 **Real-World Project**

### Banking System Application
**File:** [banking.py](file:///Users/bhavik/Desktop/coding/2%20python/banking.py)

> **A complete banking system** that brings together ALL OOP concepts!

#### ✨ Features:
- ✅ **Account Creation** with random account numbers
- ✅ **Authentication System** for secure access
- ✅ **Deposit & Withdrawal** operations
- ✅ **Balance Inquiry** functionality
- ✅ **Abstract Base Classes** for enforcing structure

#### 🏗️ Architecture:
```python
Account (Abstract Base Class)
    ↓
SavingsAccount (Concrete Implementation)
    ├── createAccount()
    ├── authenticate()
    ├── withdraw()
    ├── deposit()
    └── displayBalance()
```

**Key Takeaway:** See how abstraction, encapsulation, and inheritance work together in a production-like application

---

## 🚀 **Quick Start**

### Prerequisites
- Python 3.x installed on your system
- Basic understanding of Python syntax

### Running the Examples

```bash
# Navigate to the directory
cd "/Users/bhavik/Desktop/coding/2 python"

# Run any example
python3 classesAndObjects.py
python3 banking.py
# ... and so on
```

> [!TIP]
> Start with `classesAndObjects.py` and work your way through to `banking.py` for a structured learning path!

---

## 📖 **Learning Path**

| Step | File | Concept | Difficulty |
|------|------|---------|------------|
| 1 | `classesAndObjects.py` | Basic class structure | ⭐ Beginner |
| 2 | `attributesAndMethods.py` | Class attributes & static methods | ⭐⭐ Beginner |
| 3 | `inheritance.py` | Inheritance & super() | ⭐⭐ Intermediate |
| 4 | `polymorphism.py` | Operator overloading | ⭐⭐⭐ Intermediate |
| 5 | `abstractionAndEncapsulation.py` | Data hiding & interfaces | ⭐⭐⭐ Intermediate |
| 6 | `banking.py` | Complete application | ⭐⭐⭐⭐ Advanced |

---

## 💡 **Key Concepts Covered**

<table>
<tr>
<td width="50%">

### 🎨 **Design Principles**
- Single Responsibility
- Encapsulation
- Abstraction
- Code Reusability

</td>
<td width="50%">

### 🛠️ **Technical Skills**
- Class & Instance Variables
- Magic Methods (`__init__`, `__pow__`)
- Abstract Base Classes
- Static Methods

</td>
</tr>
</table>

---

## 🎓 **What You'll Master**

> [!IMPORTANT]
> By working through these examples, you'll gain:

- ✨ **Solid OOP Foundation** - Understand the four pillars of OOP
- 🏗️ **Design Patterns** - Learn to structure code like a professional
- 🔧 **Practical Skills** - Build real-world applications with confidence
- 🚀 **Best Practices** - Write clean, maintainable, and scalable code

---

## 🤝 **Contributing**

Feel free to:
- Add more examples
- Improve existing code
- Fix bugs or typos
- Suggest new features

---

## 📝 **Notes**

> [!NOTE]
> Some code uses `is` for integer comparison (e.g., `if userChoice is 1`). In production code, use `==` for value comparison. The `is` operator checks object identity, not equality.

---

<div align="center">

### 🌟 **Happy Coding!** 🌟

*Master Object-Oriented Programming, one concept at a time*

---

**Made with ❤️ for Python learners everywhere**

</div>
