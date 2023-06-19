where python
- to get all the python installations on the PC

echo %var_name%
- prints the system variable's value on terminal

python -m <module name>
(m for module)
- option to run a python module

python -m virtualenv venv
- creates a virtual environment using the "virtualenv" package with the name of the folder as "venv"

- after activating the venv, the "venv/Scripts" gets added to the PATH of the venv along with the global PATH variables.

pip install -e .
- installs local project in “editable” mode.
- Editable installs allow you to install your project without copying any files. Instead, the files in the development directory are added to Python’s import path. This approach is well suited for development and is also known as a “development installation”.

cookiecutter
- it is a template making package which setups a template folder based on a json template structure provided to it.
- it is like automating the template setup for any task for the developers to maintai n a same template for different developement tasks

octoprint dev plugin:new <new_plugin_name>
- creates a template folder for plugin developement using cookiecutter

cd <new_plugin_name>
octoprint dev plugin:install
- installs the local plugin in editable mode to the python environment
- behind the scenes this command also just runs the "pip install -e ." command.

.pth file is created in site-packages folder to refer to the path to the editable install made to the python.