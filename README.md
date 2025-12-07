# 📘 Gradebook Analyzer
_A project by **Trijal Garg**_

The **Gradebook Analyzer** is a Python console application that analyzes student marks, assigns grades, computes statistics, and supports both **manual input** and **CSV file input**.

## 🚀 Features
- Manual input mode with validation (0–100 marks)
- CSV input mode (`marks.csv`)
- Calculates:
  - Average
  - Median
  - Maximum score
  - Minimum score
- Assigns grades (A–F)
- Shows pass/fail lists
- Displays formatted results table

## 📁 Project Structure
```
Gradebook-Analyzer/
│── gradebook.py
│── marks.csv
└── README.md
```

## ▶️ How to Run
### Manual Mode
```
python gradebook.py
```
Choose:
```
1. Manual Input
```

### CSV Mode
```
2. CSV Input
```

Use CSV format:
```
Trijal,82
Anuj,79
Jay,90
```

## 🧪 Error Handling
- Invalid integers
- Marks outside 0–100
- Missing CSV file
- Invalid CSV lines

## 👨‍💻 Author
**Trijal Garg**  
Date: 22/11/25
