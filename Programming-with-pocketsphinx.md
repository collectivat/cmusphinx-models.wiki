In order to access the full capabilities of `pocketsphinx` toolkit we need to be able to access its internal functions, i.e. we need to use code. There are various wrappers for `pocketsphinx` and in these examples we will use the python one. 

# Python installation
Let's make sure that we have a modern version of python. Additionally to install python libraries we want to have pip, and we also would like to work with virtual environments, through `virtualenv`. This way we keep our local environment clean and work in isolated environments for each python project.
 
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