Login to Cirrus

```sh
SHARED=/work/d011/d011/shared
umask 0002
module use $SHARED/modules

export DEVITO_LOGGING=DEBUG
export DEVITO_ARCH=nvc
export DEVITO_PLATFORM=nvidiaX
export DEVITO_LANGUAGE=openacc

module load sc-23
cd $SHARED/software/devito/fast
```