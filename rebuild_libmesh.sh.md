    #!/usr/bin/env bash

    SCRIPT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"

    export LIBMESH_DIR=$SCRIPT_DIR/../libmesh/installed
      cd $SCRIPT_DIR/../libmesh
      #rm -rf installed
      cd - >/dev/null # Make this quiet

    export METHODS=${METHODS:="opt oprof dbg"}

    cd $SCRIPT_DIR/../libmesh

    cd build

    ../configure --with-methods="${METHODS}" \
                 --prefix=$LIBMESH_DIR \
                 --enable-silent-rules \
                 --enable-unique-id \
                 --disable-warnings \
                 --disable-cxx11 \
                 --enable-unique-ptr \
                 --enable-openmp $*
                 
    LIBMESH_JOBS=${MOOSE_JOBS:-1}

      make -j ${JOBS:-$LIBMESH_JOBS} && \
        make install
