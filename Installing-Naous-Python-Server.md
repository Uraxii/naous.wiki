# Installing Naous Python Server

## Table of Contents

- [Quick Setup](<#quick-setup>)
- [Install Python](<#install-python>)
- [Setup Virtual Environment](<#install-virtual-environment>)
- [Running the server](<#running-the-server>)
- [Using VSCode](<#using-vscode>)

## Summary

This install guide assumes you have already cloned the repo and have a local copy of the files. If you have not already done so, please go do that first and then return here to proceed with server setup.

In order to run the Python server for Naous, you will generally need to do the steps below. Read the info further down this document for details.

1. Install Python (v3.13.9)
2. Install the virtual environment
3. Enter the environment and install dependencies via pip
4. Run the server (while still in the environment)

## Quick Setup

If you just want the commands without the fluff, follow these steps:

1. Install Python v3.13.*
2. From the `godot/server` directory, run: `python -m venv --prompt naous venv`
3. Run the venv activate script: Windows=`./venv/Scripts/Activate.ps1` | Linux=`source ./venv/bin/activate`
4. Install dependencies by running: `pip install -r requirements.txt`
5. Change directory to `godot/server/server` and run: `uvicorn app:app --reload`
6. When you want to stop running the server, use `Ctrl+C` to stop it running. You can also exit the venv by running: `deactivate`

## Install Python

You will specifically want a 3.13.* version of Python to run the server. At time of writing, 3.13.9 is the most recent stable release.

> Windows

You can download the installer from here and run it like any other executable

- [Download Python for Windows](https://www.python.org/downloads/windows/)

> Linux

You can use `brew` to install Python with a command like the following:

```brew install python@3.13.9```

## Install Virtual Environment

Note that your exact steps will vary slightly based on your OS platform of choice (Windows or Linux).

- Windows: PowerShell is recommended as your terminal.
- Linux: Your built-in bash terminal is recommend.

### 1. Create the virtual environment
  
  This will set up a localized context for running this server such that it won't rely on other programs on your computer. The purpose of this is to encapsulate everything the server needs all within the project itself so you won't have to worry about anything outside of the project breaking things.

- Enter the `godot/server`directory and run:

```bash
python -m venv --prompt naous venv
```

After running this, you will have a new `venv` folder within the current directory. This will include a handful of other folders (names vary by OS) as well as a `pyvenv.cfg` file. Open that file with you favorite text editor to check the following settings:

- `home`: This should point to the directory on your computer where your v3.13.* install of Python resides. If you have any other versions of Python installed and on your PATH, this may not be correct. If it doesn't match, you can manually update the path here to point to that v3.13.* directory.
- `version`: Ensure this matches the version of Python you installed, such as v3.13.9
- `executable`: This should point to the actual `python.exe` file in your v3.13.* install directory. If it doesn't, update it to do so like with the `home` setting above.
- `command`: The first half of this should match your setting for `executable` - update it if necessary. This is followed by `-m venv --prompt="naous"` which you can leave as-is. The last part should point at the path to your virtual environment directory for the server, which should be something like `PATH_TO_PROJECT\godot\server\venv`

```
Windows Python installs usually go in the `AppData/Local/Programs` directory. So your path value for the above settings may look something like: C:\Users\USERNAME_HERE\AppData\Local\Programs\Python\Python313
```

### 2. Start the virtual environment

   This will "enter" the virtual environment. While your terminal runs in this context, it will use the systems locally installed to this project.

   Run the appropriate command below and your terminal prompt should now start with the text `(naous)`

> Windows

   ```PowerShell
   ./venv/Scripts/Activate.ps1
   ```

> Linux

   ```bash
   source ./venv/bin/activate
   ```

### 3. Install the dependencies using `pip`

   The project repo already includes a `requirements.txt` file that defines the dependencides. Now we just need to use `pip` to read that file and install what's defined in there. By doing this while inside the virtual environment, the installation will be independently attached to this project via the virtual environment.

   From the `godot/server/` directory while in the virtual environment:

   ```bash
   pip install -r requirements.txt
   ```

## Running the server

- Enter the virtual environment as described above via the `activate` script.

- Start the server by changing your directory to `godot/server/server` and then run `uvicorn app:app --reload`.

- Stop the server by pressing `Ctrl+C`.

- Exit the virtual environment by typing `deactivate`.

# Using VSCode

If you want to use VSCode and its built-in terminal for working on the server, here are some things you'll need to setup or consider to get things running properly.

## Install extensions

This will vary based on your OS and such. Upon opening a code file, VSCode will typically prompt you to install any extensions it detects may be helpful for interpreting that file (eg. install the Python extension for a `.py` file). You will also need any terminal related extension for your particular system.

## Environment config

VSCode likes to setup it's *own* virtual environment for projects. If you haven't setup the virtual environment as described above before opening VSCode, it will probably ask you to create one for the project as a whole. Instead, we can point it to the virtual environment we want to use already once we've set it up. You can do this via the VSCode terminal even if you haven't set everything up already, you will just need to dismiss any prompts asking you to create an environment first and then tweak a few things.

1. Install Python as described above.
2. Open the terminal within VSCode and follow the steps described above to setup the virtual environment.
3. **(VSCODE)** Set Interpreter: Open the settings for VSCode and switch the tab at the top to `Workspace`. Then in the search box type `interpreter`. On the left nav you should see `Python` listed. If not, you need to install the Python extension still. If it is there (and you don't have a ton of other extensions installed), you should see a setting called `Default Interpreter Path` here. The setting may or may not be empty depending on other actions you've taken within VSCode. Regardless, ensure that this path points to the Python executable file inside your `venv` directory. That should look something like this:
```
Windows: PATH_TO_PROJECT\godot\server\venv\Scripts\python.exe
Linux: PATH_TO_PROJECT\godot\server\venv\bin\python.exe
```
<img width="1689" height="420" alt="set vscode python path" src="https://github.com/user-attachments/assets/428e1f21-c9ea-4018-8687-a9edb1f91551" />


