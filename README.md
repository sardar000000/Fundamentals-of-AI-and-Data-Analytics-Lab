# Fundamentals of Artificial Intelligence & Data Analytics Lab

Lab programs for the Fundamentals of Artificial Intelligence & Data Analytics lab.

## Experiments

| No. | Experiment | Folder |
|---|---|---|
| 1 | Student data processing with CSV input and a REST API | [Experiment-1-Student-Data-Processing](Experiment-1-Student-Data-Processing/) (output and screenshot inside) |

## Experiment 1 - Student Data Processing

Reads student marks from `students.csv`, calculates total, percentage, grade and pass/fail status, fetches extra details (email, phone, city, company) from `https://jsonplaceholder.typicode.com/users/{id}`, and saves the combined result to `combined_students.json`. If the API is unavailable, the program uses `sample_api.json` instead.

### Requirements

- Python 3
- `requests` (`pip install requests`)

### Run

```bash
cd Experiment-1-Student-Data-Processing
python student_data_processing.py
```

### Files

- `student_data_processing.py`: the program.
- `students.csv`: sample input with five students (`id,name,math,science,english,computer`).
- `sample_api.json`: fallback user data for ids 1–5, saved from the same API.
- `combined_students.json`: generated output.
- `output.txt` and `output_screenshot.png`: console output from a test run.

### Output screenshot

![Experiment 1 output](Experiment-1-Student-Data-Processing/output_screenshot.png)
