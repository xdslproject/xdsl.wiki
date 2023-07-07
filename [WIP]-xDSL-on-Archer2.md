### Using python3.11 on archer2
Archer2 by default does not offer python 3.11
So we build it from source in order to use with xDSL

Using:
- https://docs.archer2.ac.uk/user-guide/python/
- https://ubuntuhandbook.org/index.php/2021/10/compile-install-python-3-10-ubuntu/

```bash
module load PrgEnv-gnu
wget -c https://www.python.org/ftp/python/3.11.0/Python-3.11.0.tar.xz
tar -Jxf Python-3.11.0.tar.xz
cd Python-3.11.0/
mkdir ../mypython3.10
./configure --enable-optimizations --prefix=/work//d011/d011/gbisbas/mypython3.10/
make -j4
make install
```
Then add to path:


```bash
export PATH="/work/d011/d011/gbisbas/mypython3.10":$PATH
./mypython3.10/bin/python3.11 --version
# Python 3.11.0
# Cerate new virtual env
mkdir ../environments/python311
./bin/python3.11 -m venv ../environments/python311/
source environments/python311/bin/activate
```

#  Prepare custom shared environment

```sh
export SHARED=/work/d011/d011/shared
module use $SHARED/modules
module load sc-23
cd $SHARED
cd software/devito/fast/

```

