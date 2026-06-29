# Deloitte Virtual Internship - Task 1

## Project Overview
This project converts two different JSON data formats into one common standardized format using Python.

The program:
- Reads JSON files
- Detects input format
- Converts data into expected format
- Validates output using unit tests

## Files Used
- `main.py` → Main Python program
- `data-1.json` → Input JSON Format 1
- `data-2.json` → Input JSON Format 2
- `data-result.json` → Expected Output JSON

## Technologies Used
- Python 3
- JSON Module
- Unittest Module
- Datetime Module

## Features
- Converts Format 1 to standard format
- Converts Format 2 to standard format
- Converts ISO timestamp to milliseconds
- Automatically detects data type
- Runs test cases for validation

## Functions
### convertFromFormat1()
Converts JSON data from format 1 into required output format.

### convertFromFormat2()
Converts JSON data from format 2 into required output format.

### main()
Checks input type and calls appropriate conversion function.

## How to Run
1. Install Python
2. Keep all files in same folder:
   - main.py
   - data-1.json
   - data-2.json
   - data-result.json

3. Run command:
```bash
python main.py
```

## Expected Output
```text
Ran 3 tests in 0.00s
OK
```

## Learning Outcomes
Through this task, I learned:
- JSON data handling in Python
- Data transformation
- Unit testing
- File handling
- Timestamp conversion

## Author
Pavani Goud
