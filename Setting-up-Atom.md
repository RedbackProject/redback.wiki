# Setting up Atom for Redback  

[Atom](https://atom.io/) is a hackable text-editor from Github.  We’ll be using Atom, plus a few plugins, to work with Redback code.

##Versions:  
Atom: latest  
Linter: 1.2.4 (to preserve compatibility with linter-moose).

##Plugins:

###Autocomplete-clang:  
This gives us autocompletion for *.C files.  
  
Install from within atom; Then from command prompt within Redback directory, run:
    
    make clang_complete
    
This generates a .clang_complete file in the Redback directory, that has references to objects in both Moose and Redback.  This functionality is implemented in Moose's makefile.

###Autocomplete-moose:  
Similar, but for *.i moose input files.  Install from atom; no config needed.

###Clang-format:  
This is a tool that auto-formats your code.  It is customizable by having a .clang_format file in your project's root folder.  

Note that it will not produce code that is 100% moose-compliant (more like 80%).  To produce 100% compliant code, instead run `./formatter.sh` (see [this page](https://github.com/pou036/redback/wiki/Passing-moose_tests)).

####Installation:  
First, install the plugin from atom.  Then go to Atom->Preferences->Clang-format:

1. Change the ‘Executable’ line to:
/opt/moose/clang_3.7.0/bin/clang-format
2. Untick all the Format on Save functions.
3. You can tweak the formatting using the .clang-format file under the Redback directory. 

####To Use:  
with the plugin installed, go to Packages->Clang-format->Format to format your code.


###Linter: 

We will be installing an old version of Linter, because linter-moose is dependent on this old version.

####Installation:  
In Atom, go to Atom->Install Shell Commands.  Then open a command prompt and type in:
    
    apm install linter@1.2.4
    
###Linter-moose:  
We will use this to lint our .C code (think of it like the real-time spellcheck in Word, but for C code).
It has a few bugs and is temperamental, but it’s better than not having it.

####Installation:  
Install from atom.

####Bugs:  
1. This will sometimes produce nonsense if you have more than one file open that has errors.  Workaround: close all files except one.
2. It will complain about binary operators in this statement: template<>.  Workaround: ignore it.
 
###Switch-header-source:  

This lets you switch between .h and .C files within a project quickly.
####Installation:  
Install from atom.
####To Use:  
Right-click anywhere in the text-file and click Switch header/source.
