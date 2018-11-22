En aquesta secció explicarem com instal·lar les eines de formació i desenvolupament de CMUSphinx. A diferència de l'ús casual de `pocketsphinx`, és necessari descarregar i compilar el codi de CMUSphinx per executar tasques avançades com ara la formació i adaptació de models acústics.

# Instal·lació
Per als passos següents, necessitem descarregar i compilar tres de les eines CMUSphinx; és a dir, `sphinxbase`, `sphinxtrain`, així com `pocketsphinx`. Les versions més actualitzades estan a [github](/cmusphinx). Per tant, simplement cloneu els tres dipòsits.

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

A continuació, pas a pas compilarem `sphinxbase`, `sphinxtrain`, `pocketsphinx`; l'ordre de compilació és important només per a `sphinxbase` que ha de venir primer.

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

## Mac OSX
Hi ha una solució fàcil per descarregar i compilar la base de codis per a Mac OSX. Totes les tasques de compilació explicades anteriorment estan encapsulades en un `brew 'personalitzat. Per obtenir una explicació a fons i els propis scripts, aneu al [repositori] (/ watsonbox / homebrew-cmu-sphinx) de l'usuari watsonbox.

---

## Adaptació

Una de les funcionalitats més interessants de les eines de la parla és la capacitat de crear models específics per a situacions o parlants específiques. A partir d'un model acústic genèric, podem tenir una adaptació per a una veu d'usuari específica, una condició sonora (com soroll de fons), o un maquinari d'enregistrament específic. Podeu trobar un tutorial en profunditat a la pàgina [CMUSphinx](https://cmusphinx.github.io/wiki/tutorialadapt/). I executeu-los fàcilment utilitzant els nostres [models](https://cloud.laklak.eu/s/MY0SYpTap8w0WuK) i [recursos addicionals](https://cloud.laklak.eu/s/vQLCMWfcTXmAhtj) que inclou fitxers d'àudio per a la formació, les seves transcripcions i els fitxers de referència de ruta, preparats per a l'execució.

Per seguir els passos del tutorial, necessiteu aquests executables des de la vostra biblioteca CMUSphinx. `sphinx_fe` per a l'extracció de funcions; `pocketsphinx_mdef_convert` en cas que el fitxer mdef (mixture weights) estigui en format binari i `bw` per recopilar estadístiques de les dades d'adaptació.

Les eines d'adaptació reals són `mllr_solve` i `map_adapt` que fan referència als mètodes, la màxima resolució de la regressió lineal (MLLR) i la màxima probabilitat a posteriori (MAP). MLLR crea un fitxer de transformació que interactua amb el procés de descodificació durant el temps d'execució, mentre que MAP realment modifica els paràmetres del model acústic. Citant el tutorial de CMUSphinx:

_"MLLR is a cheap adaptation method that is suitable when the amount of data is limited. It’s a good idea to use MLLR for online adaptation. MLLR works best for a continuous model. Its effect for semi-continuous models is very limited since semi-continuous models mostly rely on mixture weights. If you want the best accuracy you can combine MLLR adaptation with MAP adaptation below. On the other hand, because MAP requires a lot of adaptation data it is not really practical to use it for continuous models. For continuous models MLLR is more reasonable."_

_"MLLR és un mètode d'adaptació lleuger que és adequat quan la quantitat de dades és limitada. És convenient utilitzar MLLR per a l'adaptació en línia. MLLR funciona millor per a un model continu. El seu efecte per als models semi-continus és molt limitat perquè els models semi-continus estan basades majoritàriament en els 'mixture weights.' Si voleu la millor precisió, podeu combinar l'adaptació MLLR amb l'adaptació de MAP a continuació. D'altra banda, perquè el MAP requereix moltes dades d'adaptació, no és pràctic utilitzar-lo per a models continus. Per als models continus MLLR és més raonable."_