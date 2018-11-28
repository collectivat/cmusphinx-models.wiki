Hi ha diverses coses que podeu fer utilitzant el _toolkit_ `pocketsphinx`. Per una vista general podeu fer una ullada al tutorial de [CMUSphinx](https://cmusphinx.github.io/wiki/tutorialbeforestart/). Però aquí us presentem alguns exemples pràctics, que són executables mitjançant el terminal.

Els exemples exactes estan en català i necessitareu els fitxers dels [models](https://cloud.laklak.eu/s/MY0SYpTap8w0WuK) i [recursos addicionals](https://cloud.laklak.eu/s/vQLCMWfcTXmAhtj). Si voleu provar els models per  castella, podeu descarregar els models de voxforge amb alguns fitxers d'àudio [aquí](https://cloud.laklak.eu/s/cMmtPnKBN6ASdiP).


# Transcripció d'àudio llarg
Totes les solucions de reconeixement automàtic de la parla (RAP) basades en núvols actuals accepten fitxers d'àudio de durada limitada, generalment al voltant de 20 segons. Però, utilitzant el _toolkit_ `pocketsphinx`, podem transcriure àudios de qualsevol durada sense caldre segmentació prèvia.

```
pocketsphinx_continuous -hmm ca-es/acoustic-model/ -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/a01c8adcf0e8bfc137ee_0.000_64.032.wav 2>/dev/null
pocketsphinx_continuous -hmm ca-es/acoustic-model/ -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/6f2a15ff600687b7973b_0.000_658.968.wav 2>/dev/null
```

Encara que el fitxer és molt llarg, l'àudio es processa de forma gradual i el text apareix immediatament a mesura que el segment hagi acabat de processar.

# Localització de paraules clau
Aquesta funcionalitat comprova si una paraula s'ha pronunciat en un àudio o no. Funciona de forma relativament ràpida i, per als productes moderns d'activació per veu, s'utilitzen algoritmes similars.

Ara mirem en quins dels aquests fitxers s'ha pronunciat la paraula _feminisme_,
```
wav/vallet/0055826ff62602db7b94_48.300_54.620.wav
wav/vallet/01ea2f6494ed37b6fdbd_421.660_429.020.wav
wav/vallet/01ea2f6494ed37b6fdbd_438.220_452.500.wav
wav/vallet/6f2a15ff600687b7973b_527.580_541.660.wav
wav/vallet/6f2a15ff600687b7973b_513.220_527.300.wav
wav/vallet/0d59f21b1beb27dbea45_106.900_114.660.wav
```

executant:
```
pocketsphinx_continuous -hmm  ca-es/acoustic-model/ -keyphrase feminisme -dict ca-es/pronounciation-dictionary.dict -infile wav/vallet/0055826ff62602db7b94_48.300_54.620.wav 2>/dev/null
```

# Llistes de paraules clau i diccionari de pronunciació
`pocketsphinx` pot buscar més d'una paraula clau alhora, a través d'un fitxer de _llista de paraules claus_. Per crear-ne un, simplement obriu el vostre editor de text preferit i escriviu-hi les paraules que voleu buscar, una en cada línia.

En aquest exemple volem buscar les paraules _no_ i _s'esverin_. Per generar l'arxiu de kws podem utilitzar l'eina `printf`, si la teniu:
```
printf "no\ns'esverin"> vallet.kws
```

i introduïu aquest fitxer a `pocketsphinx_continous` amb l'opció `-kws` en lloc del model d'idiomes.
```
pocketsphinx_continuous -hmm  ca-es/acoustic-model/ -kws vallet.kws -dict ca-es/pronounciation-dictionary.dict -infile wav/vallet/6f2a15ff600687b7973b_570.260_573.380.wav 2>/dev/null
```

Aquesta vegada, `pocketsphinx` retorna només _no_. El problema no està en els models ni en l'eina, sinó una altra cosa que s'explica en l'error. Si executeu el mateix ordre però sense el `2>/dev/null` al final, veureu l'ERROR:
```
ERROR: "kws_search.c", line 528: Word 's'esverin' in phrase 's'esverin' is missing in the dictionary
```
resulta que la paraula _s'esverin_ no es troba en el fitxer `ca-es/pronounciation-dictionary.dict`. Doncs per executar aquesta tasca, hem d'afegir-la al diccionari, utilitzant els fonemes definits en el model. [Aquí](https://github.com/collectivat/cmusphinx-models/blob/master/scripts/ipa2cmusphinx.csv) podeu trobar una taula que mostra quin caràcter de l'[Alfabet Fonètic Internacional](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet) (IPA) correspon a quin fonema CMUSphinx. Aquesta taula només s'aplica al nostre model català. Si esteu utilitzant un altre idioma o model, el símbol fonètic que utilitza `pocketsphinx` seria diferent.

Ara afegim a l'arxiu de diccionari la paraula _s'esverin_ amb la seva representació fonètica i tornem a executar. Haurem d'acabar amb _no_ i _s'esverin_ com a resultat.

Si heu pogut executar aquesta tasca amb èxit, enhorabona, ja teniu el coneixement bàsic per crear un front-end d'activació per veu.

> **NOTA**
>
> La representació d'IPA de _s'esverin_ és `səsβɛɾin`.
>
> Hi ha vàries eines lliures i obertes per obtenir l'escriptura fonètica de paraules. El més habitual és `espeak`. L'ordre en `espeak` seria:
> `espeak -vca s\'esverin --ipa -q`