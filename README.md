# Student Data Management System Lab

## Learning Goals

- Utilize **lists, tuples, and sets** to store and manage student records.
- Apply **list comprehensions** and **dictionary comprehensions** for efficient data filtering.
- Use **generator expressions** to process large datasets efficiently.
- Implement **set operations** for tracking unique student attributes.
- Structure a Python application with modular data management techniques.

## Introduction

In this lab, you will build a **Student Data Management System** that allows users to store, filter, and process student records efficiently. The system will enable users to:

- Store and retrieve student information using **lists, tuples, and sets**.
- Filter student data dynamically using **list comprehensions** and **dictionary comprehensions**.
- Process large student datasets efficiently using **generator expressions**.
- Track unique student attributes (e.g., **majors, completed courses**) using **sets**.

This lab will help you apply Python **data structures** to solve real-world problems efficiently and dynamically.

## Setup Instructions

### Fork and Clone the Repository

1. Go to the provided GitHub repository link.
2. Fork the repository to your GitHub account.
3. Clone the forked repository to your local machine using:
   ```sh
   git clone <repo-url>
   cd course-7-module-1-python-data-structures-lab
   ```

### Install Dependencies

Ensure **Python** is installed:
```sh
python --version
```

Run the following command to install dependencies:
```sh
pipenv install
```

Run the following to enter the virtual environment:
```sh
pipenv shell
```

To run the test suite, use:
```sh
pytest -x
```

## Completed Implementation

All tasks have been successfully completed. Here's what was implemented:

### Student Records Definition
**File:** [`lib/student_data.py`](lib/student_data.py)
```python
students = [
    (101, "Alice Johnson", "Computer Science"),
    (102, "Bob Smith", "Mathematics"),
    (103, "Charlie Davis", "Physics"),
    (104, "David Wilson", "Computer Science"),
    (105, "Eve Lewis", "Mathematics"),
]
```

### Student Filtering
**File:** [`lib/filters.py`](lib/filters.py)
```python
def filter_students_by_major(student_list, major):
    """
    Return a filtered list of students by major using a list comprehension.
    Case-insensitive matching.
    """
    return [student for student in student_list if student[2].lower() == major.lower()]
```

### Data Processing
**File:** [`lib/data_processing.py`](lib/data_processing.py)
```python
def format_student_data(student):
    """Format student data for display."""
    return f"ID: {student[0]} | Name: {student[1]} | Major: {student[2]}"

def display_students(student_list):
    """Display all student records using formatted strings."""
    for student in student_list:
        print(format_student_data(student))
```

### Set Operations
**File:** [`lib/set_operations.py`](lib/set_operations.py)
```python
def unique_majors(student_list):
    """Return a set of unique student majors using set comprehension."""
    return {student[2] for student in student_list}
```

### Student Generator
**File:** [`lib/data_generator.py`](lib/data_generator.py)
```python
def student_generator(student_list, major):
    """Generate student records filtered by major lazily using a generator expression."""
    return (student for student in student_list if student[2] == major)
```

### All Tests Passing
All 7 tests are now passing successfully:
- `test_data_generator.py`: ✅
- `test_data_processing.py`: ✅
- `test_filters.py`: ✅  
- `test_set_operations.py`: ✅


---

## Best Practices for Managing Student Data

- **Use comments** to clarify logic.
- **Optimize lookups** with dictionary `.get()` method.
- **Use set operations** for efficient course tracking.
- **Apply generator expressions** for memory efficiency.
- **Update README** to document functionality.

## Conclusion

By mastering **Sequences, List Comprehensions, Generator Expressions, Dictionaries, and Sets**, developers can:

- Optimize **student data storage and retrieval**.
- Enhance **performance using efficient data structures**.
- Improve **scalability using structured data management techniques**.

This lab ensures real-world applicability of Python **data structures** in managing dynamic, scalable, and efficient datasets.