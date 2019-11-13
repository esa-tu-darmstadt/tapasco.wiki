This page is intended to give an overview about the current status of the TaPaSCo on AWS port.

The current status of the development effort can be tracked in [#124](https://github.com/esa-tu-darmstadt/tapasco/pull/124)

The current status is: _Feature complete, requires cleanup_

Steps to do:
 - Add documentation
 - Rebase on 2019.10

Usage
=========

You can test TaPaSCo AWS similarly to the regular TaPaSCo experience but you have to build the correct branch:
```
git clone https://github.com/m-ober/tapasco.git
git checkout feature/aws
source path/to/vivado/settings64.sh
mkdir -p build && cd build && source ../setup.sh
cd ${TAPASCO_HOME_TOOLFLOW}/scala
./gradlew installDist
```

Now you're ready to go.

The current version of the AWS integration is based on an older pre-release of TaPaSCo 2019.10.

Building an AFI
---------------------

