# Creating a Virtual Environment in Python

A **virtual environment** is an isolated Python environment that allows you to install packages for a specific project without affecting your system-wide Python installation.

---

## Prerequisites

- Python 3.3 or later installed
- Verify Python installation:

```bash
python --version
```

or

```bash
python3 --version
```

---

## Step 1: Create a Virtual Environment

Create one spepate project folder: project

```bash
cd path/to/your/project
```

Create a virtual environment:

### Windows

```bash
python -m venv project_venv
```

### macOS/Linux

```bash
python3 -m venv project_venv
```

> **Note:** `project_venv` is the name of the virtual environment folder. You can choose any name.

---

## Step 2: Activate the Virtual Environment

### Windows (Command Prompt)

```cmd
project_venv\Scripts\activate
```

### Windows (PowerShell)

```powershell
project_venv\Scripts\Activate.ps1
```

### macOS/Linux

```bash
source project_venv/bin/activate
```

After activation, your terminal prompt will look similar to:

```text
(project_venv) C:\Users\YourName\project>
```

or

```text
(project_venv) user@machine:~/project$
```

---

## Step 3: Install Packages

Use `pip` to install packages inside the virtual environment.

Example:

```bash
pip install pypdf
```

Install multiple packages:

```bash
pip install numpy pandas matplotlib
```

---

## Step 4: View Installed Packages

```bash
pip list
```

---

## Step 5: Save Dependencies

Generate a `requirements.txt` file:

```bash
pip freeze > requirements.txt
```

Example output:

```text
numpy==2.3.1
pandas==2.3.0
requests==2.32.3
```

---

## Step 6: Install Dependencies from requirements.txt

```bash
pip install -r requirements.txt
```

---

## Step 7: Deactivate the Virtual Environment

When you're done working:

```bash
deactivate
```
