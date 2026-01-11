# Notes
- For new Ubuntu update 22.04, Ubuntu prevents installing packages with pip into the system Python to avoid breaking the OS. You cannot just pip install globally anymore. You must use a virtual environment:
```
sudo apt update
sudo apt install -y python3 python3-pip python3-venv python3-dev build-essential
```
- To activate venv in wsl (Ubuntu) terminal: source venv/bin/activate
- Ensure to add an `__init__.py` to each subfolder in the backend to ensure that the folder is recognised as a module so you can import from it and it organises code into sub-packages.