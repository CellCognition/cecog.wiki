## Prerequisites

* get an github account
* install git
```
sudo apt-get install git
git config --global user.name "Your Name"
git config --global user.email your_email@gmail.com
```

* generate add your ssh key
`ssh-keygen -t dsa -C your_email@gmail.com`
`cat ~/.ssh/id_dsa.pub`
* copy&paste that output and add it as ssh key on github
* install cmake
`sudo apt-get install cmake`

## Installing dependencies
`sudo apt-get install python-h5py`
`sudo apt-get install python-scipy`
`sudo apt-get install python-qt4`
`sudo apt-get install python-matplotlib`
`sudo apt-get install python-drmaa`
`sudo apt-get install python-pyamf`
`sudo apt-get install python-qt4-dev`
`sudo apt-get install pyqt4-dev-tools`
`sudo apt-get install libhdf5-serial-dev`
`sudo apt-get install python-sklearn`

### vigra
`sudo apt-get build-dep python-vigra`
`git clone https://github.com/ukoethe/vigra.git`
`mkdir build`
`cd build`
`cmake ..`
`make`
`sudo make install`

### libsvm 2.89
`wget http://www.csie.ntu.edu.tw/~cjlin/libsvm/oldfiles/libsvm-2.89.zip`
`unzip libsvm-2.89.zip`
`cd libsvm-2.89/python`
`python setup.py build`
`sudo pytnon setup.py install`

## CellCognition
`git clone https://github.com/CellCognition/cecog.git`
`cd cecog`
`git submodule init`
`git submodule update`
edit paths to libraries in setup.py (if required)
python setup.py build
* Local installation
`python setup.py install --prefix=/home/vmplanet/cecog_1.4/ --install-data=/home/vmplanet/cecog_1.4/share/cellcognition`
* System installation
`python setup.py install`



