## Problem 1: having missing point in the learned structuring elements.
Solved. The new equation shows below:  
<a href="https://www.codecogs.com/eqnedit.php?latex=$A=\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\omega_{i}&space;x_i})&plus;b_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A=\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\omega_{i}&space;x_i})&plus;b_i$" title="$A=\ln(\sum _{i=1}^{n}\mathrm{e}^{\omega_{i} x_i})+b_i$" /></a>.  
The grayscale structuring elements:  
![](images/dilation_grayscale.png) 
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
<a href="https://www.codecogs.com/eqnedit.php?latex=A=\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\omega_{i}&space;x_i})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?A=\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\ln(\sum&space;_{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1&plus;\mathrm{e}^x}\omega_{i}&space;x_i})" title="A=\frac{\mathrm{e}^x}{1+\mathrm{e}^x}\ln(\sum _{i=1}^{n}\mathrm{e}^{\frac{\mathrm{e}^x}{1+\mathrm{e}^x}\omega_{i} x_i})" /></a>.  

The sigmoid function can be considered as smooth sign function, which makes automatically learning dilation or erosion possible.
In the experiment, the single layer MorphNet can learn the dilation and erosion.

# Classification  
![](images/structure.png)  
The classification of geometry shapes.  
Training: 2000 images in each class; testing: 500 images in each class. 5 classes totally.  

CNN: training accuracy: about 98%, testing accuracy: 98.56%, converges in 70 epochs.  
MorphNet: training accuracy: almost 100%, testing accuracy: about 83.32%, but converges in 30 epochs.
## Morphological Residue for classification
![](images/residue.png)  
In this network, training accuracy: around 99%, testing accuracy: around 85%. converges in 20 epochs.

## Increase the Dataset
After increase the dataset to 20,000 images in each class for training, 5,000 images in each class for testing. Therefore, there's 100,000 images for training, 25,000 images for testing.  

CNN: training accuracy: around 99%, testing accuracy: 99.5%, converges in 10 epochs.  
![](images/cnn_acc.png)   
Training accuracy for CNN.  
![](images/cnn_loss.png)   
Loss curve for CNN.  
Morphological residue: training accuracy: around 99%, testing accuracy: 98.89%, converges in 10 epochs.  
![](images/train_acc.png)   
Training accuracy for Morphological residue.  
![](images/training_loss.png)   
Loss curve for Morphological residue.  
The training result of CNN and Morphological residue is approaching. But morphological residue has much fewer parameters.  

## Morphological residue classification on traffic sign dataset  
Train on German Traffic Sign Benchmark dataset. There're 39209 images in total. 31,367 images for training, 7842 images for testing. During the preprocessing, convert all the images to grayscale images, and resize them to 28*28.

Result on CNN: training accuracy converges at about 94%, testing accuracy is 97.94%, in 200 epochs.  
Morphological residue: training accuracy converges at about 98%, testing accuracy is 95.35%%, in 50 epochs; with dropout, 96.49% testing accuracy in 50 epochs.
 
Training accuracy and loss curve for MNN:  
![](images/training_loss_mnn.png)  
![](images/train_acc_mnn.png)  

The result on compliment of test images:  
Traffic sign: 5% test accuracy by Mophorlogical residue.  

testing accuracy      | CNN     | MNN    
-------- | :-----------:  | :-----------: 
MNIST     | 99.7%     | 98.93%  
geometry shapes     | 99.5%     | 98.89%  
traffic sign     | 97.94%     | 96.49%  
cirfar 10     | 96.53%     | around 23%  

# Further Applications of MorphNet
