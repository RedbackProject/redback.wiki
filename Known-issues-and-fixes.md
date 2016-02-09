###The postprocessor in Peacock doesn't work

See this thread: https://groups.google.com/forum/#!topic/moose-users/VzU3yapallM

To fix, uninstall PyQt4.

OSX: 
    
    sudo conda uninstall pyqt

Linux/VM: 
    
    cd ~/../../opt/moose/miniconda
    sudo ./conda uninstall pyqt