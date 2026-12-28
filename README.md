# Student Management System

A simple command-line Student Management System written in Python. It allows users to add, delete, edit, and query student information stored in memory during the program's runtime.

## Features

- **Add Student Information** — Enter a student's name, gender, and phone number.
- **Delete Student Information** — Remove a student by their ID number.
- **Edit Student Information** — Update an existing student's name, gender, and phone number.
- **Query All Student Information** — Display a table of all stored students.
- **Exit Confirmation** — Prompts for confirmation before quitting.

## Requirements

- Python 3.x

No external dependencies are required.

## Usage

Run the program from the command line:

```bash
python student-management-system.py
```

You will be presented with a menu:

```
==============================
Student Management System V10.0
1. Add Student Information
2. Delete Student Information
3. Edit Student Information
4. Query all student information
0. Exit the system
==============================
Please enter the number corresponding to the function:
```

Enter the number corresponding to the action you want to perform.

### Menu Options

| Option | Action |
|--------|--------|
| `1` | Add a new student (prompts for name, gender, phone number) |
| `2` | Delete a student by ID number |
| `3` | Edit a student's details by ID number |
| `4` | Display all student records |
| `0` | Exit the system (requires `Yes` confirmation) |

## How It Works

- Student records are stored in a global list (`stu_info`) as dictionaries with keys `name`, `sex`, and `phone`.
- Student IDs are 1-based, corresponding to the order in which records were added.
- Data is **not persisted** — all records are lost when the program exits.

## Code Structure

| Function | Description |
|----------|-------------|
| `print_menu()` | Displays the main menu. |
| `add_stu_info()` | Prompts for and appends a new student record. |
| `del_stu_info(student)` | Deletes a student record by 1-based index. |
| `modify_stu_info()` | Updates an existing student record by ID. |
| `show_stu_info()` | Prints all student records in a formatted table. |
| `main()` | Runs the main loop and dispatches menu selections. |

## Example Session

```
==============================
Student Management System V10.0
1. Add Student Information
2. Delete Student Information
3. Edit Student Information
4. Query all student information
0. Exit the system
==============================
Please enter the number corresponding to the function: 1
Please enter the new students name: Alice
Please enter the new students gender: F
Please enter the new student phone number: 1234567890
Added successfully!
```

## Known Limitations

- No input validation for empty fields or non-numeric IDs.
- Deleting or editing with an out-of-range ID will raise an error.
- Student data is stored only in memory and is not saved to a file or database.
- Gender input is free-form (no enforced format).

## License

This project is provided for educational purposes. Feel free to use and modify it.
