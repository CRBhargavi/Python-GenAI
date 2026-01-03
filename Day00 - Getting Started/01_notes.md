    # Day 0 — Getting Started with Python

    ## Why Learn Python?
    Python is beginner-friendly, used by top companies, and powers everything from websites to AI. It’s a great first language for anyone.

    ---

    ## What is Python?
    Python is a popular, high-level programming language known for its simplicity, readability, and versatility. It is widely used in web development, data science, AI, automation, and more.

    - Easy to learn and use
    - Large community and library support
    - Great for beginners and professionals

    ## What is IDLE?
    IDLE (Integrated Development and Learning Environment) is Python’s built-in editor and shell. It allows you to write, run, and debug Python code interactively.

    - Comes installed with Python
    - Simple interface for quick testing
    - Good for learning basics

    ## What is VS Code?
    Visual Studio Code (VS Code) is a free, powerful code editor from Microsoft. It supports Python and many other languages, with features like:

    - Syntax highlighting
    - Code completion
    - Integrated terminal
    - Extensions for Python, Jupyter, Git, and more
    - Debugging tools

    ## Other Python Editors
    - PyCharm: Advanced IDE for Python
    - Jupyter Notebook: Interactive coding and data visualization
    - Sublime Text, Atom: Lightweight editors

    ## How to Install Python

    ### Step-by-Step Setup
    1. Go to [python.org/downloads](https://www.python.org/downloads/)
    2. Download Python 3.x for your operating system (Windows, Mac, Linux)
    3. Run the installer
        - On Windows, check “Add Python to PATH” before clicking Install
        - On Mac, use the downloaded package
        - On Linux, use your package manager (e.g., `sudo apt install python3`)
    4. Open your terminal or command prompt
    5. Type `python --version` or `python3 --version` to check installation

    ### Setting Up VS Code for Python
    1. Download and install [VS Code](https://code.visualstudio.com/)
    2. Open VS Code and install the Python extension (search for “Python” in Extensions)
    3. Open a folder for your Python projects
    4. Create a new file: `hello.py`
    5. Type `print("Hello, Python!")` and run it

    ### Setting Up IDLE
    1. Open IDLE from your Start Menu or Applications
    2. Type Python code in the shell or create a new file
    3. Press F5 to run your code

    ### Setting Up Jupyter Notebook
    1. Install Jupyter with `pip install notebook`
    2. Run `jupyter notebook` in your terminal
    3. Create a new notebook and type Python code in cells

    ---
    1. Visit [python.org](https://www.python.org/downloads/)
    2. Download the latest version (Python 3.x)
    3. Run the installer and follow instructions
    4. Verify installation:
    - Open terminal/command prompt
    - Type `python --version` or `python3 --version`

    ## How to Run Python Code

    ### Quick Start
    - In terminal: `python filename.py` or `python3 filename.py`
    - In VS Code: Click the Run button or use the integrated terminal
    - In IDLE: Press F5
    - In Jupyter: Shift+Enter to run a cell

    ---
    ## Basic Python Workflow
    1. Open your editor (VS Code, IDLE, Jupyter)
    2. Create a new `.py` file
    3. Write your code
    4. Save the file
    5. Run the file and check the output
    6. Fix any errors and try again

    ---
    ## How to Create a Project Folder
    1. Make a new folder for your Python work (e.g., `python-for-genai`)
    2. Inside, create files like `day01.py`, `notes.txt`, etc.
    3. Organize by topic or day for easy access

    ---
    ## How to Use the Terminal
    - Open terminal in VS Code with ``Ctrl+` ``
    - Use commands like `cd` to change folders, `ls` or `dir` to list files
    - Run Python files with `python filename.py`

    ---
    ## How to Install Packages
    Use pip to add new libraries:
    ```sh
    pip install requests
    ```
    If you get a permissions error, try:
    ```sh
    pip install --user requests
    ```

    ---
    ## How to Get Help
    - Use Google or Stack Overflow for error messages
    - Check the official [Python documentation](https://docs.python.org/3/)
    - Ask questions in Python forums or communities

    ---
    ## Common Mistakes Beginners Make
    - Forgetting to save files before running
    - Mixing tabs and spaces for indentation
    - Not converting input to numbers (`int()` or `float()`)
    - Missing colons in `if`, `for`, `def`, etc.
    - Using wrong file extension (should be `.py`)

    ---
    ## Quick Python Cheat Sheet
    - Print: `print("Hello")`
    - Variable: `x = 5`
    - Input: `name = input("Enter your name: ")`
    - If: `if x > 0:`
    - For loop: `for i in range(5):`
    - Function: `def greet():`
    - List: `mylist = [1, 2, 3]`
    - Dictionary: `mydict = {"a": 1}`

    ---
    ## Getting Comfortable
    - Try typing and running small code snippets
    - Break things and fix them—this is how you learn
    - Don’t worry about mistakes; every error is a lesson

    ---
    ## Hands-On Tasks
    1. Install Python and verify with `python --version`.
    2. Install VS Code and Python extension.
    3. Create and run your first Python file: `hello.py` with `print("Hello, world!")`.
    4. Try running code in IDLE and Jupyter Notebook.
    5. Explore the terminal: navigate folders, run Python files.

    ---
    ## Troubleshooting Tips
    - If Python isn’t found, check your PATH or reinstall.
    - If VS Code doesn’t detect Python, restart VS Code or select the interpreter.
    - If pip fails, try `python -m pip install <package>`.
    - For errors, read the message and search online.

    ---
    ## First Project: Hello World
    Create a file called `hello.py` and type:
    ```python
    print("Hello, world!")
    ```
    Run it in your editor or terminal. Celebrate your first Python program!
    - Try typing and running small code snippets
    - Break things and fix them—this is how you learn
    - Don’t worry about mistakes; every error is a lesson

    ---
    **Day 0 is your launchpad. Set up your tools, explore, and get ready for Python adventures!**
    - In IDLE: Open IDLE, type code, press F5 to run
    - In VS Code: Open a `.py` file, click Run or use terminal
    - In terminal: `python filename.py` or `python3 filename.py`

    ## Python File Types
    - `.py`: Standard Python script
    - `.ipynb`: Jupyter Notebook file

    ## What is a Variable?
    A variable stores data in your program. Example:
    ```python
    name = "Asha"
    age = 21
    ```

    ## What is a Data Type?
    Data types define the kind of data a variable holds:
    - `int`: Integer
    - `float`: Decimal
    - `str`: String (text)
    - `bool`: True/False

    ## What is a Function?
    A function is a reusable block of code. Example:
    ```python
    def greet(name):
        print(f"Hello, {name}!")
    ```

    ## What is a Library?
    A library is a collection of pre-written code you can use. Example:
    ```python
    import math
    print(math.sqrt(16))
    ```

    ## What is a Package?
    A package is a collection of modules (files) grouped together. You install packages using `pip`.

    ## What is pip?
    `pip` is Python’s package manager. Use it to install libraries:
    ```sh
    pip install requests
    ```

    ## What is a Terminal?
    A terminal (or command prompt) lets you run commands and scripts. VS Code and IDLE have built-in terminals.

    ## What is an IDE?
    IDE stands for Integrated Development Environment. It combines code editing, running, and debugging tools in one place.

    ## What is a Comment?
    Comments are notes in your code that Python ignores. Use `#` for single-line comments.
    ```python
    # This is a comment
    ```

    ## What is Indentation?
    Indentation is how Python knows which code belongs together. Always use consistent spaces or tabs.

    ## What is a Print Statement?
    `print()` displays output in Python.
    ```python
    print("Hello, world!")
    ```

    ## What is an Error?
    An error (or bug) is a problem in your code. Python will show an error message to help you fix it.

    ---

    **Day 0 is your foundation. Explore, experiment, and get comfortable with your tools before starting Day 1!**