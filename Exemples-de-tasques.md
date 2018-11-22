Hi ha diverses coses que podeu fer utilitzant el kit d'eines `pocketsphinx`. Per una visió general podeu donar una ullada al tutorial de [CMUSphinx](https://cmusphinx.github.io/wiki/tutorialbeforestart/). Però aquí us ensenyarem alguns exemples pràctics, que són executables mitjançant del terminal.

Els exemples exactes estan en català i necessitarà els fitxers dels [models](https://cloud.laklak.eu/s/MY0SYpTap8w0WuK) i [recursos addicionals](https://cloud.laklak.eu/s/vQLCMWfcTXmAhtj).

# Transcripció d'àudio llarga
Totes les solucions de reconeixement automàtic de la parla (RAP) basades en núvol moderns accepten fitxers d'àudio de durada limitada, generalment al voltant de 20 segons. Tanmateix, utilitzant el kit de eines `pocketsphinx`, podem transcriure àudio de qualsevol longitud sense necessitat de pre-segmentació.

```
pocketsphinx_continuous -hmm ca-es/acoustic-model/ -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/a01c8adcf0e8bfc137ee_0.000_64.032.wav 2>/dev/null
pocketsphinx_continuous -hmm ca-es/acoustic-model/ -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/6f2a15ff600687b7973b_0.000_658.968.wav 2>/dev/null
```

Fins i tot si el fitxer és molt llarg, l'àudio es processa de forma gradual i el text apareix immediatament a mesura que el segment ha acabat de processar.

# Localització de paraules clau
Aquesta funcionalitat comprova si una paraula s'ha pronunciat en un àudio o no. Funciona de forma relativament ràpida i, per als productes moderns d'activació per veu, s'utilitzen algoritmes similars.

Investiguem en quins dels aquests fitxers s'ha pronunciat la paraula _feminisme_,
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
`pocketsphinx` pot cercar més d'una paraula clau a la vegada fent servir un fitxer de _llista de paraules claus_. Per crear-ne, simplement obriu el vostre editor de text preferit i escriviu les paraules que voleu cercar cadascuna en una altra línia.

En aquest exemple volem buscar les paraules _no_ i _s'esverin_. Per generar l'arxiu de kws ràpidament podem utilitzar l'eina `printf`, si ho teniu:
```
printf "no\ns'esverin"> vallet.kws
```

i introduïu aquest fitxer a `pocketsphinx_continous` usant l'opció `-kws` en lloc del model d'idiomes.
```
pocketsphinx_continuous -hmm  ca-es/acoustic-model/ -kws vallet.kws -dict ca-es/pronounciation-dictionary.dict -infile wav/vallet/6f2a15ff600687b7973b_570.260_573.380.wav 2>/dev/null
```

Aquesta vegada, `pocketsphinx` acaba de retornar _no_. El problema no està en els models ni en l'eina, però és una altra cosa que s'explica en l'error. Si executeu el mateix ordre però sense el `2>/dev/null` al final, veureu l'error:
```
ERROR: "kws_search.c", line 528: Word 's'esverin' in phrase 's'esverin' is missing in the dictionary
```
resulta que la paraula _s'esverin_ falta en el fitxer `ca-es/pronounciation-dictionary.dict`. Doncs per executar aquesta tasque, hem d'afegir-la, utilitzant els fonemes definits en el model. Podeu trobar una taula [aquí](https://github.com/collectivat/cmusphinx-models/blob/master/scripts/ipa2cmusphinx.csv), que mostra quin caràcter de [Alfabet Fonònic Internacional](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet)(IPA) correspon a quin fonema CMUSphinx. Aquesta taula només s'aplica al nostre model català, si esteu utilitzant qualsevol altre llenguatge o model, el símbol fonètic que utilitza `pocketsphinx` seria diferent.

Hauríeu d'acabar amb _no_ i _s'esverin_ com a resultat.

Si heu pogut executar aquesta tasca amb èxit, enhorabona, ja teniu el coneixement bàsic per crear un front-end d'activació de la veu.

> **NOTA**
>
> La representació d'IPA de _s'esverin_ és `səsβɛɾin`.
>
> Hi ha múltiples eines lliures i obertes per obtenir l'escriptura fonètica de paraules. El més comú és `espeak`. L'ordre a `espeak` seria:
> `espeak -vca s\'esverin --ipa -q`