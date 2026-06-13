# Setup
### Create environment for windows
Open PowerShell 7 and run the following commands:
``` bash
py -m venv C:\venvs\bbpl
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
C:\venvs\bbpl\Scripts\Activate.ps1
```

### Install fake bpy module (Blender API)
``` bash
cd C:\venvs\bbpl\Scripts
python.exe -m pip install --upgrade pip
python.exe -m pip install fake-bpy-module-latest
python.exe -m pip install --upgrade fake-bpy-module-latest
```

### Set VSode Python interpreter
In VSCode, press `Ctrl+Shift+P`, then select `Python: Select Interpreter`, 
and choose the interpreter located at `C:\venvs\bbpl\Scripts\python.exe`.
`Ctrl+Shift+P` -> Python: Restart Language Server.

# Best Practices
- Follow the official Blender best practices for addon development:
"Blender best_practice": "https://docs.blender.org/api/current/info_best_practice.html"