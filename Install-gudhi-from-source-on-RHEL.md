### Download source

https://gforge.inria.fr/frs/download.php/latestzip/5253/library-latest.zip

### Install cmake from source (yum base repos have old version -- 2.8)
```
wget https://cmake.org/files/v3.6/cmake-3.6.2.tar.gz
tar -zxvf cmake-3.6.2.tar.gz
cd cmake-3.6.2
sudo ./bootstrap --prefix=/usr/local
sudo make
sudo make install
```
Add `PATH=$PATH:usr/local/bin` to `~/.bashrc`

### Build gudhi
```
cd /path-to-gudhi/
mkdir build
cd build/
cmake ..
cd python
make
```

Ref: https://gudhi.inria.fr/python/latest/installation.html#