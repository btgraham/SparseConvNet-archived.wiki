### Dependencies:
1. An Nvidia CUDA sm_20 capable graphics card and the [CUDA SDK](https://developer.nvidia.com/cuda-downloads)
2. The [OpenCV](http://opencv.org/) library
3. The [Armadillo](http://arma.sourceforge.net/) library
4. Google's [Sparsehash](https://code.google.com/p/sparsehash/downloads/list) library

To install dependencies 2-4 on Ubuntu:
sudo apt-get install libarmadillo-dev libboost-dev libopencv-core-dev libopencv-highgui-dev
wget https://sparsehash.googlecode.com/files/sparsehash_2.0.2-1_amd64.deb
sudo dpkg -i sparsehash_2.0.2-1_amd64.deb

### To test the CNN:
1. Put the [CIFAR-10 .bin data files](http://www.cs.toronto.edu/~kriz/cifar-10-binary.tar.gz) in the Data/CIFAR10/ folder
2. Execute "make cifar10 && ./cifar10"
