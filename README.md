# Fundamentals of Artificial Intelligence & Data Analytics Lab

Lab programs for the Fundamentals of Artificial Intelligence & Data Analytics lab.

## Experiments

| No. | Experiment | Folder |
|---|---|---|
| 1 | Student data processing with CSV input and a REST API | [Experiment-1-Student-Data-Processing](Experiment-1-Student-Data-Processing/) (output and screenshot inside) |

## Experiment 1 - Student Data Processing

Reads student marks from `students.csv`, calculates total, percentage, grade and pass/fail status, fetches extra details (email, phone, city, company) from `https://jsonplaceholder.typicode.com/users/{id}`, and saves the combined result to `combined_students.json`. If the API is unavailable, the program uses `sample_api.json` instead. If `students.csv` is missing, the program creates it from the sample marks in the code.

### Requirements

- Python 3
- `requests` (`pip install requests`)

### Run

```bash
cd Experiment-1-Student-Data-Processing
python program1.py "Pritham Sardar"
```

Without the name argument, the program uses the default name `Pritham Sardar`.

### Files

- `program1.py`: the program. It prints the student name as the first line of the console output. The name can be given on the command line (`python program1.py "Name"`); without it, the program uses `Pritham Sardar`.
- `students.csv`: input marks for six students (`id,name,math,science,english,computer`).
- `sample_api.json`: fallback user data for ids 1–6, saved from the same API.
- `combined_students.json`: generated output.
- `output.txt`: full console output from the test run.
- `output_1_run.png`: screenshot of the console run.
- `output_2_json.png` and `output_3_json.png`: screenshots of the first three and last three students in `combined_students.json`.

### Output screenshots

1. Console run

![Output 1 - console run](Experiment-1-Student-Data-Processing/output_1_run.png)

2. combined_students.json (students 1–3)

![Output 2 - combined_students.json part 1](Experiment-1-Student-Data-Processing/output_2_json.png)

3. combined_students.json (students 4–6)

![Output 3 - combined_students.json part 2](Experiment-1-Student-Data-Processing/output_3_json.png)
