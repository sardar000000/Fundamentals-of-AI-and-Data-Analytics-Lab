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
- `output.txt`: full console output from a test run.
- `output_1_console.png`, `output_2_summary.png`, `output_3_json.png`: the three output screenshots.
- `output_screenshot.png`: the combined console screenshot from the first run.

### Output screenshots

1. Console summary table

![Output 1 - console summary table](Experiment-1-Student-Data-Processing/output_1_console.png)

2. Topper and saved file

![Output 2 - topper and saved file](Experiment-1-Student-Data-Processing/output_2_summary.png)

3. Combined JSON (first student)

![Output 3 - combined_students.json](Experiment-1-Student-Data-Processing/output_3_json.png)
