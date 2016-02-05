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

Note that it will not produce code that is 100% moose-compliant (more like 80%).  To produce 100% compliant code, instead run `./formatter.sh` in the Redback folder(see [this page](https://github.com/pou036/redback/wiki/Passing-moose_tests)).

####Installation:  
First, install the plugin from atom.  Then go to Atom->Preferences->Clang-format:

1. Change the ‘Executable’ line to:
/opt/moose/clang_3.7.0/bin/clang-format
2. Untick all the Format on Save functions.
3. You can tweak the formatting using the .clang-format file under the Redback directory. 

####To Use:  
with the plugin installed, go to Packages->Clang-format->Format to format your code.


###Linter: 

Install from Atom.  This is required for Linter-clang.

###Linter-Clang:

Install from Atom.  This gives in-line error detection for your .C and .h files.

#### Configuration:

After it is installed, click on Atom->Preferences->Packages-> Linter-clang; add the following line to the `Clang Included Paths` in the settings menu:

`~/projects/moose; ~/projects/redback`

###Switch-header-source:  

This lets you switch between .h and .C files within a project quickly.
####Installation:  
Install from atom.
####To Use:  
Right-click anywhere in the text-file and click Switch header/source.

###External-open:
This lets you open various non-text files (e.g. xslx, docx) in the appropriate applications, straight from the tree view.
####Installation:
Install from atom.  
####To use:
right-click on an item to open using the OS default application.

###Multirow-tabs:
If you're like me, you'll have more files open at once than can be displayed in the tab bar. This lets the tab bar go to multiple rows. 
####Installation:
Install from atom.  
####To use:
Press control-alt-M to toggle between single-row and multirow.

###Lucid-tabs:
Similar to above, this makes it easier to have many tabs open, by coloring them according to file extension.
####Installation:
Install from atom.  You will also need to edit the config file in `~/.atom/packages/lucid-tabs/styles/lucid-tabs.less`; here's mine:
    
    @import "lucid-mixins";
    
    .lucid-tab('.c', rgb(60, 120, 168));
    .lucid-tab('.C', rgb(60, 120, 168));
    .lucid-tab('.cpp', rgb(252,216,76));
    .lucid-tab('.h', rgb(252,128,27));
    .lucid-tab('.i', rgb(214,233,245));
    .lucid-tab('.py', rgb(60, 120, 168));
    .lucid-tab('.e', rgb(50, 90, 162));
    .lucid-tab('.sh', #29abde);
    .lucid-tab('.csv', #29abde);
    .lucid-tab('.$', rgb(107,125,196));
    
###Advanced-open-file:
The default open dialog in OSX is awful.  This is much better.
####Installation:
Install from atom.
####To use:
Press control-alt-O to open the Open dialog.  As well as the GUI, it accepts cut-pasted strings with autocomplete.

###Fonts:
It's important that the code looks nice, because you'll be staring at it all day.  This gives you many different choices in programming fonts.
####Installation:
Install from atom.  
####To use:
You can switch the fonts from the package's Settings menu.

