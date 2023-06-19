- make a new folder "devel" (short for developement)
- cd devel
- git clone https://github.com/OctoPrint/OctoPrint
- cd OctoPrint
- python -m virtualenv venv
- venv/Scripts/activate.bat
- pip install -e .[develop,plugins]
- pip install "cookiecutter>=1.4,<1.7"

- cd ..
- octoprint dev plugin:new helloworld
- cd OctoPrint-HelloWorld
- octoprint dev plugin:install (or python setup.py develop)

You can override pretty much all of the metadata defined within setup.py from within your Plugin itself.

- babel.js is a translator that turns different versions & varieties of JS down into ES5, a commonly shared version of JS (one that all browsers can read)
