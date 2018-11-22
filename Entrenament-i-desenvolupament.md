En aquesta secció explicarem com instal·lar les eines de formació i desenvolupament de CMUSphinx. A diferència de l'ús casual de 'pocketsphinx', és necessari descarregar i compilar el codi de CMUSphinx per executar tasques avançades com ara la formació i adaptació de models acústics.

# Instal·lació
Per als passos següents, necessitem descarregar i compilar tres de les eines CMUSphinx; és a dir, 'sphinxbase`, `sphinxtrain`, així com `pocketsphinx`. Les versions més actualitzades estan a [github](/cmusphinx). Per tant, simplement cloneu els tres dipòsits.

```
git clone https://github.com/cmusphinx/sphinxbase
git clone https://github.com/cmusphinx/sphinxtrain
git clone https://github.com/cmusphinx/pocketsphinx
```
---
## Debian Linux
Primer ens assegurem que els requisits estan instal·lats
```
sudo apt-get install pkg-config autoconf automake libtool
```

A continuació, pas a pas compilarem 'sphinxbase', `sphinxtrain`, `pocketsphinx`; l'ordre de compilació és important només per a 'sphinxbase' que ha de venir primer.

A continuació tenim les opcions de compilació per a una instal·lació local, per tant amb l'ús de prefixos. En cas contrari, feu una instal·lació a tot el sistema com a superusuari.
**`sphinxbase`**
```
./autogen.sh --prefix=~/sphinx/local
./configure --prefix=~/sphinx/local
make
make check
make install
```

**`sphinxtrain`**
```
./autogen.sh --prefix=~/sphinx/local --with-sphinxbase=~/sphinx/local --with-sphinxbase-build=<your-sphinxbase-dir>
./configure --prefix=~/sphinx/local --with-sphinxbase=~/sphinx/local --with-sphinxbase-build=<your-sphinxbase-dir>
make
make check
make install
```

**`pocketsphinx`**
```
./autogen.sh --prefix=~/sphinx/local --with-sphinxbase=~/sphinx/local --with-sphinxbase-build=<your-sphinxbase-dir>
./configure --prefix=~/sphinx/local --with-sphinxbase=~/sphinx/local --with-sphinxbase-build=<your-sphinxbase-dir>
make
make check
make install
```

Si els heu compilat amb un prefix, com a pas final, heu d'afegir aquests "paths" al vostre `./profile`. Només heu d'utilitzar un editor de text per afegit les línies a baix al fitxer de `./profile` i no us oblideu de fer `source ./profile` en la vostra sessió de actual de terminal.

```
export PATH=/home/user/sphinx/local/bin:$PATH
export LD_LIBRARY_PATH=/home/baybars/scripts/sphinx/local/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=/home/baybars/scripts/sphinx/local/pkgconfig:$PKG_CONFIG_PATH
```