In this section we explain how to install the training and development tools for CMUSphinx. As opposed to the casual usage of `pocketsphinx`, it is necessary to download and compile the CMUSphinx codebase for executing the advanced tasks such as training and adapting acoustic models.

# Installation
For the following steps, we need to download and compile three of the CMUSphinx tools; namely `sphinxbase`, `sphinxtrain` as well as `pocketsphinx`. The most up to date versions are in [github](/cmusphinx). Hence simply clone the three repositories.

```
git clone https://github.com/cmusphinx/sphinxbase
git clone https://github.com/cmusphinx/sphinxtrain
git clone https://github.com/cmusphinx/pocketsphinx
```
---
## Debian Linux

## Mac OSX
There is an easy solution for downloading and compiling the codebase for Mac OSX. All of the compilation tasks explained above is encapsulated in a custom `brew`. For an in depth explanation and the scripts themselves, please go to the [repository](/watsonbox/homebrew-cmu-sphinx) of the user watsonbox.

---
