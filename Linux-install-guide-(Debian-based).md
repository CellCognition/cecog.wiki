## Prerequisites

* get a github account
* install and configure git
```
sudo apt-get install git
git config --global user.name "Your Name"
git config --global user.email your_email@gmail.com
```

# in a clean linux environment you may need to extend the library path
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:"/usr/local/lib"
```

* generate and add your ssh key
```
ssh-keygen -t dsa -C your_email@gmail.com`
cat ~/.ssh/id_dsa.pub
```
* copy&paste the output and add it as ssh key on github (personel account settings)
* install cmake
```
sudo apt-get install cmake
```

## Installing dependencies
```
sudo apt-get install python-h5py
sudo apt-get install python-scipy
sudo apt-get install python-qt4
sudo apt-get install python-matplotlib
sudo apt-get install python-drmaa
sudo apt-get install python-pyamf
sudo apt-get install python-qt4-dev
sudo apt-get install pyqt4-dev-tools
sudo apt-get install libhdf5-serial-dev
sudo apt-get install python-sklearn
```

### VIGRA (>=1.8.0)
```
sudo apt-get build-dep python-vigra
git clone https://github.com/ukoethe/vigra.git
cd vigra
mkdir build
cd build
cmake ..
make
sudo make install
```

You may export the ```LD_LIBRARY_PATH``` according to your installation prefix (e.g. /usr/local/lib) in your  .bashrc or use ```ldconfig``` to setup the path similarly.

### libsvm 2.89
```
wget http://www.csie.ntu.edu.tw/~cjlin/libsvm/oldfiles/libsvm-2.89.zip
unzip libsvm-2.89.zip
cd libsvm-2.89/python
python setup.py build
sudo python setup.py install
```

## CellCognition
```
git clone https://github.com/CellCognition/cecog.git
cd cecog
git submodule init
git submodule update
```
A source tarball including the battery package will be made available soon.

* edit paths to libraries in setup.cfg for instance
```
include_dirs=/usr/local/include/
library_dirs=/usr/local/lib/
```

* then execute
```
python setup.py build
```
* Local installation into <install_path>
```
python setup.py install --prefix=<install_path>
PYTHONPATH=$PYTHONPATH:<install_path>/lib/python<version>/site-packages/ CecogAnalyzer.py
```
or add \<install_path\>/lib/python<version>/site-packages/ permanently to your environment

* System installation
```
sudo python setup.py install
CecogAnalyzer.py
```
