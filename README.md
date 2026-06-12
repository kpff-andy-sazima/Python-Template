# Structural Notebook

## Introduction

This project uses a workflow based on Python with Jupyter notebooks.

A Jupyter notebook is a special type of file that combines text blocks (written in markdown syntax) and code blocks (most often, Python, but it can be many other languages). This notebook can be exported (with special sauce) to obtain a nicely formatted, automatically generated PDF report of all your calculations.

There is a glossary of the common programming tools needed at the end of this README.

## Setup

To properly use this workflow, you need to go through a small bit of setup.

### Getting the necessary software

1. Get a text editor that can edit Jupyter notebooks. I highly recommend VSCode for its ease of setup and use. You can also use Jupyterlab or Google Collab. Any of these will work great. I will assume from here on that you are using VSCode.
2. Install UV on your computer. Open a Powershell window (just search for "Powershell" in the windows menu or open the terminal in VSCode). Run `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`. This will install UV on your computer. This is necessary for the next step.

### Installing the necessary Python packages

1. Open the VSCode explorer to the directory containing this file.
2. Open "pyproject.toml" in VSCode. Change the "name" and "description" fields to be what you want. The name cannot have spaces, so use "-" or "_" for spaces. The description can be whatever you want.
3. Open the VSCode terminal. It should automatically be pointed to the directory containing this file.
4. Install all the necessary Python packages with UV by entering `uv sync` in the terminal. There may be warnings for certain packages--this is okay. There may also be some errors. This may require some further setup of UV (hopefully, not).
5. Be sure the virtual environment is activated by entering `.\.venv\Scripts\Activate.ps1` in the terminal. If you run into an error with "SecurityError" or "UnauthorizedAccess", enter `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force` into the terminal, run it, then rerun the first code block in this step.

## Using the notebook

The Jupyter notebook can be renamed to whatever you want. I would choose something that makes it obvious what the calcs do and for what (e.g., building_a_seismic, section_4_gravity_takeoff, etc.).

Open the notebook. You will see some cells already populated. Update the info in the first cell that is surrounded by `---` at the top and bottom. This info automatically populates the titleblock of the KPFF calc pad.

The first code block has all the imported packages and functions you need, along with a cell magic (`%reset -f`) for ensuring the notebook resets when rerun. Feel free to add or remove any packages you need!

The next code block changes some settings for the "handcalcs" package.

Below these first few blocks is open for whatever you want to change. You will largely want to use "handcalcs" with the `%%render` cell magic for doing your calcs. This is paired with "forallpeople" to add in automatic units handling and rendering. I also developed multiple tools for nicely displaying tables and text, along with some other helper functions.

## Glossary

This glossary is NOT in alphabetical order. Instead, it is in the order needed for each concept to lead to the next.

- Program: A set of instructions (code) read by a computer to perform a task.
- Programming: Writing a program.
- Text editor: A piece of software meant to make it easy to read code. Typically, a text editor colrs different text to enhance readability of different parts of code. This is called "syntax highlighting".
- VSCode: A highly configurable and capable text editor. For our use, it allows for the viewing and editing of Jupyter notebooks; however, it can edit any code.
- Python: A free and open source programming language designed for readability and extensibility. It is commonly the first programming language learned by people nowadays.
- Package: A collection of Python code written by others to complete specific tasks. You can download packages and use their code to help you solve your own problems (rather than writing your own tools over and over).
- Pip: Python's builtin package manager.
- UV: A third-party package manager for Python. Much faster than Pip.
- Virtual Environment: An installation of Python with all the packages you want for the current project. You can have many installations of Python on the same computer with different collections of packages for different applications.
- Shell: Software for interacting with computer with text-based commands. This is the original way to do things on your computer before the graphical user interface (GUI) was invented. Rather than pointing and clicking, you tell the computer what to do with text.
- Powershell: A shell on all Windows computers.
- Terminal: Software where you interact with the shell. You tell the shell what to do by entering commands in a terminal.