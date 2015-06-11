# Getting started

1. Redback is a MOOSE application, so the first thing you need is to install MOOSE, following the instruction on that page: http://mooseframework.org/getting-started/

1. With MOOSE installed (and tested), you can now install Redback in a similar manner:
  1. Clone the project from GitHub

        cd ~/projects
        git clone https://github.com/pou036/redback.git
        cd ~/projects/redback
        git checkout master

  1. Compile

    make -j4

  1. Test

    ./run_tests -j4