# TaskManager

A Python-based command-line task management application that allows users to create, organize, edit, search, and remove tasks. The application uses CSV files for persistent data storage and Pandas for managing and manipulating task records.

## Features

- **Create Tasks:** Add tasks with a title, description, due date, and priority level.
- **View Tasks:** Display saved tasks in a structured tabular format.
- **Edit Tasks:** Modify existing task information.
- **Delete Tasks:** Remove individual tasks from the task list.
- **Priority Filtering:** Filter tasks based on Low, Medium, or High priority.
- **Date-Based Organization:** Sort tasks by due date and priority.
- **CSV Persistence:** Store task information locally using CSV files.
- **Task Management Menu:** Navigate application functionality through an interactive command-line interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Pandas | CSV data management and manipulation |
| OS | File existence checks and file operations |
| Datetime | Date parsing and formatting |
| CSV | Persistent task storage |

## Project Structure

```text
TaskManager/
├── TaskManager.py
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- Pandas

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ArianR03/TaskManager.git
```

2. Navigate into the project directory:

```bash
cd TaskManager
```

3. Install the required dependency:

```bash
pip install pandas
```

### Running the Application

Execute the following command:

```bash
python TaskManager.py
```

The application initializes its CSV storage file if one does not already exist and displays the task management menu.

## Application Menu

The application provides the following operations:

| Option | Operation |
|---|---|
| 1 | Add Tasks |
| 2 | View Tasks |
| 3 | Edit Tasks |
| 4 | Delete Tasks |
| 5 | Search Tasks |
| 6 | Clear Tasks |
| 7 | Exit |

## Data Storage

Task information is stored locally in `Task_Manager.csv`.

Each task contains the following fields:

- Task
- Description
- Date
- Priority

Pandas DataFrames are used to read, modify, organize, and write task records back to the CSV file.

## Learning Objectives

This project demonstrates practical applications of:

- Python programming and application logic.
- File handling and local data persistence.
- Data manipulation using Pandas.
- Working with dates and timestamps.
- CRUD (Create, Read, Update, Delete) operations.
- Command-line application development.

---

**Author:** Arian Rasoli  
**Repository:** [TaskManager](https://github.com/ArianR03/TaskManager)
