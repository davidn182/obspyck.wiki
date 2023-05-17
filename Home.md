I was having trouble installing obspyck with Anaconda. If you have the same problems, this is how I installed it manually:

# Installation

1. Clone the repository
```shell
git clone https://github.com/megies/obspyck.git /Users/localadmin/GitHub/obspyck
cd /Users/localadmin/GitHub/obspyck
```
2. Create a virtual environment.
```shell
(base) $ python -m venv obspyck_env
```
3. Activate the virtual env
```shell
source obspyck_env/bin/activate
```

4. Install packages using pip
```shell
pip install -e .
pip install pyproj
pip install PyQt5
```

The `-e` flag stands for "editable" and allows you to make changes to the code in your local repository and see the effects immediately without reinstalling the package.


> [!hint] Modify the Environment's PATH (for calling from anywhere):
> To make the virtual environment callable from anywhere in the terminal, you need to modify the environment's PATH variable.
> Identify the path to the virtual environment's `bin` directory. It will be `my_env/bin` for macOS/Linux or `my_env\Scripts` for Windows.
> Add the full path to the virtual environment's `bin` directory to the PATH variable:

For macOS/Linux (in the terminal):
```shell
vim ~/.bashrc
```

Add these lines to the file
```vim
alias obspyck_env="source /Users/localadmin/GitHub/obspyck/obspyck_env/bin/activate"
```

Reload shell's configuration file to apply the changes
```shell
source ~/.bashrc
```

