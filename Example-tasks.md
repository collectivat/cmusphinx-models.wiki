There are multiple things you can do using `pocketsphinx` toolkit. There is a good overview as a part of the [CMUSphinx tutorial](https://cmusphinx.github.io/wiki/tutorialbeforestart/). But here are some practical examples, which are executable through the command line.

The exact examples are in Catalan and uses these files. 

# Long audio transcription
All of the modern cloud based Automated Speech Recognition (ASR) solutions, accepts audio files of limited length, usually around 20 seconds. However by using `pocketsphinx` toolkit, we can transcribe audio of any length without the need for pre-segmentation.

```
pocketsphinx_continuous -hmm ca-es/acoustic-model / -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/a01c8adcf0e8bfc137ee_0.000_64.032.wav 2>/dev/null
pocketsphinx_continuous -hmm ca-es/acoustic-model / -lm ca-es/language-model.lm.bin -dict ca-es/pronunciation-dictionary.dict -infile wav/long/6f2a15ff600687b7973b_0.000_658.968.wav 2>/dev/null
```

Even if the file is very long, audio is processed gradually and the text appears immediately as the segment has finished processing.

# Keyword spotting
This functionality checks whether a word has been uttered in an audio or not. It works relatively fast, and for modern voice activation products, similar algorithms are used.

Let's find out where in which of the files the word _feminisme_ has been uttered.
```
wavs/vallet/0055826ff62602db7b94_48.300_54.620.wav
wavs/vallet/01ea2f6494ed37b6fdbd_421.660_429.020.wav
wavs/vallet/01ea2f6494ed37b6fdbd_438.220_452.500.wav
wavs/vallet/6f2a15ff600687b7973b_527.580_541.660.wav
wavs/vallet/6f2a15ff600687b7973b_513.220_527.300.wav
wavs/vallet/0436ba5e760f3730f9a8_169.620_186.820.wav
```

Using the command
```
pocketsphinx_continuous -hmm  ca-es/acoustic-model/ -keyphrase feminisme -dict ca-es/pronounciation-dictionary.dict -infile wavs/vallet/0055826ff62602db7b94_48.300_54.620.wav 2>/dev/null
```