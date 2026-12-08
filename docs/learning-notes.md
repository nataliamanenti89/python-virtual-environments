
# VIRTUAL ENVIRONMENT - venv

A virtual environment allows you to isolate a project's dependencies, preventing installed libraries and their versions from interfering with other projects.

It works like an independent bubble, where each project has its own set of dependencies and specific versions (e.g.: library 1.0, 2.0, etc.).

Conventional directory names: **.venv** and **venv**.

## Creating virtual environments

1. Open a project folder in VS Code or create one using the terminal (mkdir test → cd test).

2. Inside the folder, open the terminal and run:

Windows: py -m venv .venv

Linux/macOS: python3 -m venv .venv

The dot before venv is optional. On systems such as Linux and macOS, directories that start with a dot are hidden by default. This does not mean they are protected or inaccessible.

## Why use .venv and not upload this folder to GitHub?

The .venv folder contains files specific to the virtual environment and local installation, which can take up a lot of space and cause compatibility issues on other computers.

Instead of uploading this folder, we use the requirements.txt file, which records the dependencies needed to run the project.

This way, anyone accessing the project on GitHub can create their own virtual environment and install the dependencies using the command python -m pip install -r requirements.txt.

To prevent the folder from being uploaded to GitHub, add .venv/ to the .gitignore file.

## How to activate the virtual environment?

Windows (CMD): .venv\Scripts\activate.bat

Windows (PowerShell): .venv\Scripts\Activate.ps1

Linux/macOS: source .venv/bin/activate

When activated, (.venv) usually appears at the beginning of the terminal line.

If PowerShell reports that script execution is disabled, run:

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

Then try activating the environment again.

## How to check if the virtual environment has been activated?

Windows (CMD): where python

Windows (PowerShell): where.exe python

Linux/macOS: which python

The returned path should point to the interpreter inside the .venv folder.

Another option, valid on all systems, is to run:

python -c "import sys; print(sys.executable)"

## How to check if a dependency was installed only inside the virtual environment?

Install an example library: python -m pip install pandas.

To check where it was installed: python -m pip show pandas.

Look for the Location information. If the path points to the .venv folder, the library is installed inside the virtual environment.

## How to deactivate the virtual environment?

Windows/Linux/macOS: deactivate.

To activate it again, simply run the activation command corresponding to the operating system and terminal.

## References

https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/

https://peps.python.org/pep-0405/
