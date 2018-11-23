En aquesta secció expliquem com instal·lar les eines d'entrenament i desenvolupament de CMUSphinx. A diferència de l'ús bàsic de `pocketsphinx`, és necessari descarregar i compilar el codi de CMUSphinx per a executar tasques avançades, com ara entrenament i adaptació dels models acústics.

# Instal·lació
Per als següents passos, hem de descarregar i compilar tres de les eines de CMUSphinx: `sphinxbase`, `sphinxtrain`, i també `pocketsphinx`. Les versions més actualitzades es troben en [github](/cmusphinx). Per tant, simplement cloneu els tres repositoris.

```
git clone https://github.com/cmusphinx/sphinxbase
git clone https://github.com/cmusphinx/sphinxtrain
git clone https://github.com/cmusphinx/pocketsphinx
```
---
## Debian Linux
Primer ens assegurem de que els requisits estan instal·lats
```
sudo apt-get install pkg-config autoconf make automake libtool bison python3-dev
```

Llavors, compilarem `sphinxbase`, `sphinxtrain`, `pocketsphinx` un per un i amb aquest ordre; l'ordre de compilació és important sobretot per a `sphinxbase`, que ha de ser el primer en compilar.

A continuació tenim les opcions de compilació per a una instal·lació local, per tant amb l'ús de prefixos. En cas contrari, feu una instal·lació en tot el sistema com superusuari.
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

Si heu compilat amb un prefix, llavors, per últim, heu d'afegir aquests "paths" al vostre `./profile`. Només heu d'utilitzar un editor de text per afegir les següents línies al fitxer de `./profile` i no oblideu-vos de fer `source ./profile` en la vostra sessió actual de terminal.

```
export PATH=/home/user/sphinx/local/bin:$PATH
export LD_LIBRARY_PATH=/home/baybars/scripts/sphinx/local/lib:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=/home/baybars/scripts/sphinx/local/pkgconfig:$PKG_CONFIG_PATH
```

## Mac OSX
Hi ha una solució senzilla per descarregar i compilar els codis per a Mac OSX. Totes les tasques de compilació explicades anteriorment estan encapsulades en un `brew` personalitzat. Per obtenir una explicació a fondo i els mateixos scripts, aneu al [repositori](/watsonbox/homebrew-cmu-sphinx) de l'usuari watsonbox.

---

## Adaptació

Una de les funcionalitats més interessants de les eines de la parla és la capacitat de crear models específics per a situacions o parlants específiques. A partir d'un model acústic genèric, en podem tenir una adaptació per a una veu d'usuari específic, una condició sonora (com soroll constant de fons), o un maquinari d'enregistrament específic. Podeu trobar un tutorial ampli a la pàgina [CMUSphinx](https://cmusphinx.github.io/wiki/tutorialadapt/), i podeu executar-los fàcilment utilitzant els nostres [models](https://cloud.laklak.eu/s/MY0SYpTap8w0WuK) i [recursos addicionals](https://cloud.laklak.eu/s/vQLCMWfcTXmAhtj), que inclouen fitxers d'àudio per a l'entrenament, les seves transcripcions, i els fitxers de referència de "path", tots preparats per a executar.

Per seguir els passos del tutorial, necessiteu aquests executables de la vostra biblioteca CMUSphinx: `sphinx_fe` per a l'extracció de funcions; `pocketsphinx_mdef_convert` en cas que el fitxer mdef (mixture weights) està en format binari; i `bw` per recopilar estadístiques de les dades d'adaptació.

Les eines d'adaptació són `mllr_solve` i `map_adapt` que fan referència als mètodes, _Maximum Likelihood Linear Regression_ (MLLR) i _Maximum a posteriori Probability_ (MAP). MLLR crea un fitxer de transformació que interactua amb el procés de descodificació durant el temps d'execució, mentre que MAP de fet modifica els paràmetres del model acústic. Citant el tutorial de CMUSphinx:

_"MLLR is a cheap adaptation method that is suitable when the amount of data is limited. It’s a good idea to use MLLR for online adaptation. MLLR works best for a continuous model. Its effect for semi-continuous models is very limited since semi-continuous models mostly rely on mixture weights. If you want the best accuracy you can combine MLLR adaptation with MAP adaptation below. On the other hand, because MAP requires a lot of adaptation data it is not really practical to use it for continuous models. For continuous models MLLR is more reasonable."_

_"MLLR és un mètode d'adaptació lleugera que és adequat quan la quantitat de dades és limitada. És convenient utilitzar MLLR per a l'adaptació_ online. _MLLR funciona millor per a un model continu. El seu efecte per als models semi-continus és molt limitat perquè els models semi-continus estan basats majoritàriament en els_ 'mixture weights.' _Si voleu la millor precisió, podeu combinar l'adaptació MLLR amb la de MAP a continuació. D'altra banda, com que el MAP requereix moltes dades d'adaptació, no és pràctic utilitzar-lo per a models continus. Per als models continus MLLR és més raonable."_