# ALU Back-End: API

## Description

This project is about interacting with a REST API using Python. Instead of relying on Bash scripting — which becomes unwieldy for tasks like parsing JSON, handling HTTP requests, and structuring data — this project uses Python to fetch employee data from the [JSONPlaceholder API](https://jsonplaceholder.typicode.com) and organize it into different formats.

## Learning Objectives

By the end of this project, I am able to explain:

- What Bash scripting should not be used for
- What is an API
- What is a REST API
- What are microservices
- What is the CSV format
- What is the JSON format
- Pythonic naming conventions (packages, modules, classes, variables, functions, constants)
- The significance of CapWords / CamelCase in Python

## Requirements

- All scripts are interpreted on Ubuntu 14.04 LTS using Python 3.4.3
- Every file starts with `#!/usr/bin/python3`
- Every file ends with a new line
- Code follows the PEP 8 style guide
- Every module has documentation, accessible via: python3 -c 'print(import("my_module").doc)'
- Code is not executed when imported (guarded with `if __name__ == "__main__":`)
- Dictionary values are accessed using `.get()` to avoid `KeyError` exceptions
- All files are executable

## Directory: `api`

| File | Description |
|---|---|
| `0-gather_data_from_an_API.py` | Given an employee ID, fetches and displays their TODO list progress |
| `1-export_to_CSV.py` | Exports a given employee's TODO data to a CSV file |
| `2-export_to_JSON.py` | Exports a given employee's TODO data to a JSON file |
| `3-dictionary_of_list_of_dictionaries.py` | Exports TODO data for **all** employees into a single JSON file |

## Usage

```bash
python3 0-gather_data_from_an_API.py <employee_id>
python3 1-export_to_CSV.py <employee_id>
python3 2-export_to_JSON.py <employee_id>
python3 3-dictionary_of_list_of_dictionaries.py
```

## Author

Baziwe Zack Trevor
