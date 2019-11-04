### Download source

https://gforge.inria.fr/frs/download.php/latestzip/5253/library-latest.zip

### Install a recent version of gcc (yum version is old -- 4.8)

`sudo yum install devtoolset-8`

add `source scl_source enable devtoolset-8` to `~/.bashrc`

### Build cmake from source (yum version is old -- 2.8)
```
wget https://cmake.org/files/v3.6/cmake-3.6.2.tar.gz
tar -zxvf cmake-3.6.2.tar.gz
cd cmake-3.6.2
sudo ./bootstrap --prefix=/usr/local
sudo make
sudo make install
```
Add `PATH=$PATH:usr/local/bin` to `~/.bashrc`

### Build boost from source (yum version old -- 1.53)

```
wget https://dl.bintray.com/boostorg/release/1.71.0/source/boost_1_71_0.tar.gz
tar -zxvf boost_1_71_0.tar.gz
cd boost_1_71_0
./bootstrap.sh
./b2
```

ref: https://www.boost.org/doc/libs/1_71_0/more/getting_started/unix-variants.html

### Build gudhi

if using python env, `source venv/bin/activate`

```
cd /path-to-gudhi/
mkdir build
cd build/
cmake -DBOOST_ROOT=[BOOST_ROOT_DIR] -DPython_ADDITIONAL_VERSIONS=3 ..
cd python
sudo make install
```

Ref: https://gudhi.inria.fr/python/latest/installation.html#