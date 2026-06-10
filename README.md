# Python Task Management System

A task management system demonstrating advanced Python data structures including dictionaries, deques, and lists. This project showcases practical task tracking functionality with pending and completed task management.

## 📋 Overview

An educational project that implements a task management system using multiple data structure types. Demonstrates real-world application of Python collections for managing task workflows, including pending tasks, completed items, and queue-based waiting lists.

## ✨ Features

- ✅ **Task Storage** - Dictionary-based pending task storage
- ✅ **Completion Tracking** - List of completed tasks
- ✅ **Task Queue** - Deque for managing waiting tasks
- ✅ **Day Scheduling** - Tuple with day names for calendar operations
- ✅ **Task Movement** - Transfer tasks between states
- ✅ **Task Display** - User-friendly task visualization

## 🏗️ Technical Concepts

### Data Structures Used
- **Dictionary** - Key-value pairs for pending tasks
- **List** - Sequential storage for completed tasks
- **Deque** - Efficient double-ended queue for waiting tasks
- **Tuple** - Immutable day names for reference

### Operations Covered
- Dictionary creation and manipulation
- Adding/removing items from dictionary
- List append and iteration
- Deque operations and iteration
- Tuple unpacking and access
- Data structure conversion

## 🚀 How to Run

```bash
python main.py
```

## 📦 Requirements

- Python 3.6+
- Standard library (collections.deque)

## 📊 System Components

### Pending Tasks Dictionary
- Key: Task identifier (string)
- Value: Task description (string)
- Purpose: Tracks tasks that need to be done

### Completed Tasks List
- Type: List of tuples (task_id, description)
- Purpose: Records successfully completed tasks
- Access: Sequential iteration

### Waiting Tasks Queue
- Type: Deque (double-ended queue)
- Purpose: Manages tasks waiting for processing
- Operations: FIFO or priority-based processing

### Calendar Reference
- Type: Tuple of day names
- Purpose: Schedule tasks across the week
- Properties: Immutable, ordered

## 💡 Workflow

1. **Initialize** - Create empty task containers
2. **Add Tasks** - Populate pending tasks dictionary
3. **Process** - Move tasks from pending to completed
4. **Queue Management** - Add tasks from queue to pending
5. **Display** - Show current state of all tasks
6. **Report** - Summarize completed work

## 🔄 Key Methods Demonstrated

```python
# Dictionary operations
dict.popitem()                    # Remove last item
dict.items()                      # Iterate key-value pairs
dict[key] = value                 # Assignment

# List operations
list.append(item)                 # Add to end
for item in list: pass            # Iteration

# Deque operations
deque.append(item)                # Add to right
for item in deque: pass           # Iteration

# Tuple operations
for day in tuple: pass            # Iteration
tuple[index]                      # Access by index
```

## 📚 Concepts Demonstrated

- **Collection Selection** - Using appropriate data structures
- **State Management** - Tracking task states across structures
- **Workflow Implementation** - Multi-stage task processing
- **Data Structure Conversion** - Moving data between collections
- **Iteration Patterns** - Efficient traversal of collections
- **Reference Data** - Using immutable tuples for constants

## 🎯 Real-World Applications

- Task management applications
- Workflow automation
- Project management systems
- Queue-based processing
- Schedule organization
- Resource allocation

## 🔧 Extensibility

This project can be extended with:
- File persistence (save/load tasks)
- Due dates and prioritization
- Task categories or tags
- User interface
- Database integration
- Notification system

## 📝 Learning Outcomes

- Master dictionary operations
- Understand list and deque usage
- Apply tuple immutability concepts
- Implement simple workflow systems
- Choose appropriate data structures
- Build practical Python applications
