Python Project Setup, Git, and GitHub Workflow

Description

Assignment: Python Project Setup, Git, and GitHub Workflow
Project name to use: python_lab
 GitHub repository name to use and submit: python-lab
 File names to use in Github: main.py, utils.py, config.py, README.txt, .gitignore
Use these exact names for every step below so your results match the required screenshots and worksheet answers.
Part A - Project Setup Using the CLI
Create a new directory called python_lab in your home directory and move into it.
Insidepython_lab, create three subdirectories: src, tests, and docs.
Inside src, create three empty Python files: main.py, utils.py, and config.py.
Inside docs, create a plain text file called README.md and write a single line into it: My Python Lab Project. Use output redirection to write the line rather than opening an editor.
Display the full directory tree recursively and take a screenshot of the output.
Required results:
A screenshot showing the recursive directory listing with all folders and files correctly named and nested.
In the worksheet, a short paragraph describing what each command you ran does, and a second paragraph explaining why separating code into src, tests, and docs is good practice even for small projects.
Part B - Git Initialization and First Commit
Inside python_lab, initialize a new Git repository.
Create a .gitignore file in the project root and add three entries to it: one to ignore compiled Python cache folders, one to ignore compiled .pyc files, and one to ignore .env files.
Stage all files in the project.
Check the staging area to confirm what will be committed.
Make your first commit using a clear, professional commit message describing what was added.
Display the commit history to confirm the commit was recorded and take a screenshot.
Required results:
A screenshot of the commit history showing your first commit with your message.
In the worksheet, explain what .gitignore does, why the two file patterns you added matter, and what information the commit history reveals about a project's development over time.
Part C - Writing and Committing Python Code
In utils.py, define three functions:
square(n) — returns the square of a number.
is_even(n) — returns True if a number is even, False otherwise.
celsius_to_fahrenheit(c) — converts Celsius to Fahrenheit using F = (C * 9/5) + 32.
In main.py, import all three functions from utils.py. Write a program that prompts the user for a number, then prints its square, whether it is even or odd, and (treating the number as Celsius) its Fahrenheit equivalent.
Run main.py from the terminal and test it with at least three different input values.
Once the program works correctly for all test inputs, stage and commit the changes with a meaningful commit message.
Required results:
Complete, working code for both utils.py and main.py pasted into the worksheet.
A written explanation of how Python's import system connects main.py to utils.py.
Confirmation (e.g., sample terminal output) that you tested at least three different inputs.
Part D - Publishing to GitHub and Branch Workflow
Create a new public GitHub repository named python-lab. Do not initialize it with a README, since your local project already has files.
Link your local python_lab repository to the new remote repository, then push your existing commits to the main branch on GitHub.
Confirm the repository is live and take a screenshot of the GitHub repository page showing your files and commit history.
Create a new branch called feature/add-greeting.
On this branch, add a new function greet(name) to utils.py that returns a personalized greeting string, and call it from main.py.
Commit this change on the feature/add-greeting branch and push the branch to GitHub.
Open a pull request from feature/add-greeting into main, and take a screenshot of the open pull request.

