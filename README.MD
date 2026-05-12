# Jupyter Notebook and Python Script in the same file

This tutorial shows how to create a Python script that contains both Jupyter cells and regular Python script in Visual Studio Code.
This allows us to run the code as a script while also being able to execute individual cells in a Jupyter environment.

## Building the Python file

### Step 1: Create a Python file
Create a new Python file named `main.py` in your project directory.

### Step 2: Add Jupyter cell markers
In `main.py`, add the string "#%%" to indicate the start of a Jupyter cell. You can add as many cells as you like.
Example:

```python   
#%% CELL 1: 
# Press Ctrl+Enter to run this cell 
# or Shift+Enter to run this cell and advance to the next cell 

if __name__ == "__main__":
    print("Cell 1")

    #%% CELL 2: 
    # Press Ctrl+Enter or Shift+Enter to run this cell
    # or Shift+Enter to run this cell and advance to the next cell 

    print("Cell 2")

```
## Running cells in Jupyter
Click in one cell of your `main.py` then press:
- `Ctrl+Enter` to run the current cell
- `Shift+Enter` to run the current cell and advance to the next cell.

In the first execution in Visual Studio Code, you may be prompted to select a Python interpreter. Choose the one that you want to use for running your code.
## Running the script as a whole file
You can run the entire script using the command line or an IDE that supports Python. 
When you run `main.py`, it will execute all the code in the file, including the code in both cells.