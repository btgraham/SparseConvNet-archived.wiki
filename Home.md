# SparseConvNet
## A spatially-sparse convolutional neural network
### [Ben Graham](http://www2.warwick.ac.uk/fac/sci/statistics/staff/academic-research/graham/), [University of Warwick](http://www2.warwick.ac.uk/fac/sci/statistics/), 2013-2015, GPLv3

SparseConvNet is a convolutional neural network for processing sparse data on a variety of lattices, i.e.
(i) the square lattice,
(ii) the triangular lattice,
(iii) the cubic lattice,
(iv) the tetrahedral lattice, ...
![lattice](https://github.com/btgraham/SparseConvNet/blob/master/figures/lattices.png)
... and of course the hyper-cubic and hyper-tetrahedral 4D lattices as well.

Data is sparse if most sites take the value zero. For example, if a loop of string has a knot in it, and you trace the shape of the string in a 3D lattice, most sites will not form part of the knot (left). Applying a 2x2x2 convolution (middle), and a pooling operation (right), the set of non-zero sites stays fairly small:
![lattice](https://github.com/btgraham/SparseConvNet/blob/master/figures/trefoil.png)

This can be used to analyse 3D models, or space-time paths.
Here are some examples from a [3D object dataset](http://www.itl.nist.gov/iad/vug/sharp/contest/2014/Generic3D/index.html). The insides are hollow, so the data is fairly sparse. The computational complexity of processing the models is related to the [fractal dimension](http://en.wikipedia.org/wiki/Fractal_dimension) of the underlying objects.

![lattice](https://github.com/btgraham/SparseConvNet/blob/master/figures/shrec.png)
Top row: four exemplars of snakes. Bottom row: an ant, an elephant, a robot and a tortoise.

### References
1. [Spatially-sparse convolutional neural networks](http://arxiv.org/abs/1409.6070)
2. [Sparse 3D convolutional neural networks](http://arxiv.org/abs/1505.02890) BMVC 2015
3. [ICDAR 2013 Chinese Handwriting Recognition Competition 2013](http://www.nlpr.ia.ac.cn/events/CHRcompetition2013/competition/Home.html) In Task 3, a sparse CNN won with test error of 2.61%. Human performance on the test set was 4.81%.
4. [Kaggle CIFAR-10 competition](http://www.kaggle.com/c/cifar-10/leaderboard) (Training a sparse CNN, with affine and color-space distortions produced a Kaggle CIFAR-10 test error of 4.47%.)
5. [Fractional max-pooling](http://arxiv.org/abs/1412.6071) (Using fractional max-pooling, the error rate for CIFAR-10 is reduced to 3.47%. [Human performance](http://karpathy.github.io/2011/04/27/manually-classifying-cifar10/) on the CIFAR-10 test set is approximately 6%.)
6. [Kaggle Diabetic Retinopathy Detection](https://www.kaggle.com/c/diabetic-retinopathy-detection/) First place in the Kaggle Diabetic Retinopathy Detection competition.
7. [Kaggle plankton recognition competition](https://www.kaggle.com/c/datasciencebowl) In collaboration with [Ryan Munion](https://www.kaggle.com/iamthep). Podiumed. The competition solution is being adapted for research purposes.