In order to access the full capabilities of `pocketsphinx` toolkit we need to be able to access its internal functions, i.e. we need to use code. There are various wrappers for `pocketsphinx` and in these examples we will use the python one. 

# Python installation
Let's make sure that we have a modern version of python. Additionally to install python libraries we want to have pip, and we also would like to work with virtual environments, through `virtualenv`. This way we keep our local environment clean and work in isolated environments for each python project.

---
## Debian based Linux
```
sudo apt-get install python3, python-pip
sudo pip3 install --upgrade pip
sudo pip3 install virtualenv
```
## Mac OS
```
brew install pip3
pip3 install virtualenv
```
---

Now check that everything is working as expected by doing:

```
virtualenv --python=python3 venv
source venv/bin/activate
```

To exit the virtual environment just type `deactivate`.

# PocketSphinx in Python
Assuming that we already have `pocketsphinx` installed, now we want to install its python wrapper. For that we first need to install a couple of things more

---
## Debian based Linux
```
sudo apt-get install swig
sudo apt-get install libpulse-dev
```

## Mac OS
```
brew install swig
```
---

`swig` is the main wrapper tool that connects `pocketsphinx`s C code to it python wrappers. Finally we are ready to  install `pocketsphinx` for python. First activate the virtual environment via `source venv/bin/activate` and then:

```
pip install pocketsphinx
```

You can test your installation in the interactive shell by typing 
```
python -c "import pocketsphinx"
```
If you did not get the error `ImportError: No module named 'pocketsphinx'` your installation was successful.