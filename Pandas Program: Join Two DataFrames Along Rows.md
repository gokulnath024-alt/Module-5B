# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
import pandas as pd

student_data1 = pd.DataFrame({
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Arun', 'Bala', 'Charu'],
    'marks': [85, 78, 92]
})

student_data2 = pd.DataFrame({
    'student_id': ['S4', 'S5', 'S6'],
    'name': ['Divya', 'Elango', 'Farah'],
    'marks': [88, 69, 95]
})

result = pd.concat([student_data1, student_data2], axis=0)

print(result)

## Output
  student_id    name  marks
0         S1    Arun     85
1         S2    Bala     78
2         S3   Charu     92
0         S4   Divya     88
1         S5  Elango     69
2         S6   Farah     95
## Result
Thus, the Python program to join two DataFrames along rows using pd.concat() was written and executed successfully.
