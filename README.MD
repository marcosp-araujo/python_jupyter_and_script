# Jupyter Notebook and Python Script in the Same File

This tutorial shows how to create a Python script that serves as both a Jupyter notebook and a regular Python script in Visual Studio Code.
This allows us to run the code as a script while also being able to execute individual cells in a Jupyter environment.

## Configuration

### Step 1: Install the Jupyter Extension
First, you need to have the Jupyter extension installed in Visual Studio Code. You can find it in the Extensions Marketplace:

![Alt text](figures/extensions.png)

Search for "Jupyter":

![Alt text](figures/jupyter_search.png)

Install the extension provided by Microsoft.

![Alt text](figures/jupyter_install.png)

### Step 2: Install ipykernel
Now, install the `ipykernel` package in your Python environment. You may install it in your global environment using pip:

```bash
pip install ipykernel
```

If you intend to use a dedicated virtual environment, you may have to install the `ipykernel` in it. For instance, if you manage your dependencies with `uv`, you can do it like this:

```bash
uv venv .venv
.\.venv\Scripts\activate.ps1                                   
uv pip install ipykernel
```

### Step 3: Create a Python file
Create a new Python file with the ".py" extension, e.g., `main.py`, in your project directory.

### Step 4: Add Jupyter cell markers
In `main.py`, add the string **"#%%"** to indicate the start of a Jupyter cell. You can add as many cells as you like.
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
## Running
### Running cells in Jupyter

Click in one cell of your `main.py`, then press:
- `Ctrl+Enter` to run the current cell
- `Shift+Enter` to run the current cell and advance to the next cell.

In the first execution, you may be asked to install ipykernel, in case you haven't installed it yet. If so, click "Install" to proceed.

Afeter run a cell, you should see the output in the "Jupyter Interactive" window:

![alt text](figures/image-1.png)

From now on, you can run edited cells in your `main.py` and see the output in the "Jupyter Interactive" window.

You may also run the cells in a different order, or your the Interactive window, as you would do in a regular Jupyter notebook.

![Alt text](figures/image-2.png)

### Running the script as a whole file
You can run the entire script using your preferred terminal. 
Do the same as you would run any Python script, for example:

```bash
python main.py
```

Or for a virtual environment managed with `uv`:

```bash 
uv run main.py
```