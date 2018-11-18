Here you will find basic instructions to install CMUSphinx tools. Although we overlap in some respect with the [offical tutorial](https://cmusphinx.github.io/wiki/tutorial/) from CMUSphinx team, our aim is not to duplicate content but to expand on certain basic tasks and concepts. For fundamental information please consider [their page](https://cmusphinx.github.io), latest publications ([ref1], [ref2]) and their [sourceforge forum](https://sourceforge.net/p/cmusphinx/discussion/).

[ref1]: Paper1
[ref2]: Paper2

# Requirements
The instructions in this page is currently tested for Ubuntu 16.04 and Mac OS 14. 

# Tools primer
The CMUSphinx project consists of multiple tools. They have different uses and applications. The list of the tools are, as is in their website:

* Pocketsphinx — lightweight recognizer library written in C.
* Sphinxbase — support library required by Pocketsphinx
* Sphinx4 — adjustable, modifiable recognizer written in Java
* Sphinxtrain — acoustic model training tools

In this wiki we will discuss the installation steps of all except the Sphinx4.

For simple recognition tasks, Pocketsphinx is the tool you need, it is packaged and easy to setup for multiple operating systems. For development and advanced use you will need to download and compile Sphinxbase. If you want to do development in Java, Sphinx4; and finally for training acoustic models you will need Sphinxtrain. 

In the next section, we explain how to setup Pocketsphinx for casual users. However for the developers there are multiple ways of downloading these tools:

* From sourceforge CMUSphinx downloads page
* From the [subversion repository](https://sourceforge.net/p/cmusphinx/code/HEAD/tree/trunk/)
* From the [git repository](/cmusphinx/)

The best way depends on the tool and the need. As of November 2018, the most commonly used tools are most up to date in  [github](/cmusphinx/).

# Basic installation

# Downloading the necessary resources

# Example commands from the command line