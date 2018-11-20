## Problem 1: having missing point in the learned structuring elements.
Solved. The new equation shows below:  
<a href="https://www.codecogs.com/eqnedit.php?latex=$A=\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\omega_{i}&space;x_i})&plus;b_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A=\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\omega_{i}&space;x_i})&plus;b_i$" title="$A=\ln(\sum _{i=1}^{n}\mathrm{e}^{\omega_{i} x_i})+b_i$" /></a>
## Problem 2: how to create a mapping between structuring elements and the weights of MorphNet?
Remain for further research.
## Problem 3: how can we determine the structuring element from one input image and one output image with MorphNet?
A new kind of GAN?
## Problem 4: CNN can learn binary filters very well, what about grayscale filters?
For the Gaussian blur, original gaussian low-pass filter is on left hand side whereas the weights learned by CNN is on right hand side.  

![](images/gaussian_filter.png)  
![](images/gaussian_filter_5.png)  
![](images/random_3.png)  
![](images/random_5.png)

# Further improvement of MorphNet
## Automatically learn dilation/erosion
Smooth sign function. Adding smooth sign function ahead of current expression, test its performance on single layer MorphNet and multiple layer MorphNet with different structuring elements when creating target images.

# Classification  
![](images/structure.png)  
The classification of geometry shapes.  
Training: 2000 images in each class; testing: 500 images in each class. 5 classes totally.  

CNN: training accuracy: about 98%, testing accuracy: 98.56%, converges in 70 epochs.  
MorphNet: training accuracy: almost 100%, testing accuracy: about 83.32%, but converges in 30 epochs.
## Opening for classification
![](images/rename.png)  
This network is hard to converge, show the math of the gradient.

# Further Applications of MorphNet
MorphNet in medical image, e.g. classification, enhancement.

# Automatically learn dilation or erosion
<a href="https://www.codecogs.com/eqnedit.php?latex=A=\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\omega_{i}&space;x_i})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A=\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\omega_{i}&space;x_i})" title="A=\frac{\mathrm{e}^x}{1+\mathrm{e}^x}\ln(\sum _{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1+\mathrm{e}^x}\omega_{i} x_i})" /></a>.  

The sigmoid function can be considered as smooth sign function, which makes automatically learning dilation or erosion possible.
In the experiment, the single layer MorphNet can learn the dilation and erosion.