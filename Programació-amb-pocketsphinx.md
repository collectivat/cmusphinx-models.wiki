Per accedir a les funcions completes del kit d'eines `pocketsphinx` hem de poder accedir a les seves funcions internes, és a dir, hem de programmar. Hi ha diversos contenidors per a `pocketsphinx` i, en aquests exemples, utilitzarem el de python.

# Instal·lació de Python
Anem a assegurar-nos que tenim una versió moderna de python. A més, per instal·lar biblioteques de python volem tenir pip, i també ens agradaria treballar amb entorns virtuals, a través de `virtualenv`. D'aquesta manera mantenim net el nostre entorn local i treballem en entorns aïllats per a cada projecte python.

---
## Debian based Linux
```
sudo apt-get install python3, python-pip
sudo pip3 install --upgrade pip
sudo pip3 install virtualenv
```
## Mac OSX
```
brew install pip3
pip3 install virtualenv
```
---

Ara comprovi que tot funciona com s'esperava:
```
virtualenv --python=python3 venv
source venv/bin/activate
```

Per sortir de l'entorn virtual escriviu `deactivate`.

# PocketSphinx a Python
Suposant que ja tenim `pocketsphinx` instal·lada, ara volem instal·lar el contenidor de python. Per això primer hem d'instal·lar un parell de coses més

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

`swig` és l'eina de contenidor principal que connecta el codi de `pocketshinx` programmat en C amb els seus contenidors en python. Finalment estem preparats per instal·lar `pocketsphinx` per python. Primer activeu l'entorn virtual mitjançant `source venv/bin/activate` i després:

```
pip install pocketsphinx
```