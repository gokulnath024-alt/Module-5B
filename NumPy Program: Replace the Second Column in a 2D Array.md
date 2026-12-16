# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
import numpy as np

arr = np.array(eval(input("Enter the 2D array: ")))
new_col = np.array(eval(input("Enter the new column: ")))

arr = np.delete(arr, 1, axis=1)
arr = np.insert(arr, 1, new_col, axis=1)

print("Updated array:")
print(arr)

## Output
Enter the 2D array: [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
Enter the new column: [10, 11, 12]
Updated array:
[[ 1 10  3]
 [ 4 11  6]
 [ 7 12  9]]
## Result
Thus, the NumPy program to delete the second column of a 2D array and insert a new column in its place was written and executed successfully.
