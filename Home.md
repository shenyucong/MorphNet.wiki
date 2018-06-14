# MorphNet
MorphNet is a neural network that involved with morphology operations, dilation, erosion, etc.
## Dilation operation
Dilation operation actually is maximum operation. However, max() function is not constant, so certainly not differential. Therefore, we cannot update the parameters with back propagation. Our goal is to construct a constant differential function to simulate the max() function.  
Below is our constructed max() function.  

<a href="https://www.codecogs.com/eqnedit.php?latex=$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}&plus;k\mathrm{e}^{x_2}&plus;...&plus;k\mathrm{e}^{x_n})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}&plus;k\mathrm{e}^{x_2}&plus;...&plus;k\mathrm{e}^{x_n})/k$" title="$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}+k\mathrm{e}^{x_2}+...+k\mathrm{e}^{x_n})/k$" /></a>  
## Erosion operation
Erosion operation is opposite to dilation layer, so we will use the function below:  

<a href="https://www.codecogs.com/eqnedit.php?latex=$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}&plus;k\mathrm{e}^{-x_2}&plus;...&plus;k\mathrm{e}^{-x_n})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}&plus;k\mathrm{e}^{-x_2}&plus;...&plus;k\mathrm{e}^{-x_n})/k$" title="$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}+k\mathrm{e}^{-x_2}+...+k\mathrm{e}^{-x_n})/k$" /></a>

## Dilation layer
In the construction of the dilation layer, we introduce the weights <a href="https://www.codecogs.com/eqnedit.php?latex=$\omega$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\omega$" title="$\omega$" /></a>, so the expression of dilation layer would be:  
<a href="https://www.codecogs.com/eqnedit.php?latex=$A=\ln(\sum&space;_{i=1}^{n}k\omega_{i}\mathrm{e}^{x_i})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A=\ln(\sum&space;_{i=1}^{n}k\omega_{i}\mathrm{e}^{x_i})/k$" title="$A=\ln(\sum _{i=1}^{n}k\omega_{i}\mathrm{e}^{x_i})/k$" /></a>  
where <a href="https://www.codecogs.com/eqnedit.php?latex=$A$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A$" title="$A$" /></a> is the feature map, the output of this dilation layer, and <a href="https://www.codecogs.com/eqnedit.php?latex=$x_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_i$" title="$x_i$" /></a> is the element on the masked area of the input matrix.

## Erosion layer
Erosion layer is similar to the dilation layer, we also introduce the weights <a href="https://www.codecogs.com/eqnedit.php?latex=$\omega$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\omega$" title="$\omega$" /></a>, make the expression of erosion layer as:  
<a href="https://www.codecogs.com/eqnedit.php?latex=$A=-\ln&space;(-k\sum&space;_{i=1}^{n}\omega_{i}\mathrm{e}^{x_i})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A=-\ln&space;(-k\sum&space;_{i=1}^{n}\omega_{i}\mathrm{e}^{x_i})/k$" title="$A=-\ln (-k\sum _{i=1}^{n}\omega_{i}\mathrm{e}^{x_i})/k$" /></a>  
where <a href="https://www.codecogs.com/eqnedit.php?latex=$A$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$A$" title="$A$" /></a> is the feature map, the output of this erosion layer, and <a href="https://www.codecogs.com/eqnedit.php?latex=$x_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$x_i$" title="$x_i$" /></a> is the element on the masked area of the input matrix.

##Further Improvements . 
Automatically learn dilation or erosion. Here constant and differential similarity of sign function is required. Let the original expression times tanh function:  
<a href="http://latex.codecogs.com/gif.latex?A%3D%5Cfrac%7Be%5Ez-e%5E%7B-z%7D%7D%7Be%5Ez&plus;e%5E%7B-z%7D%7Dln%28%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Comega_%7Bi%7De%5E%7Bx_i%7D%29" target="_blank"><img src="http://latex.codecogs.com/gif.latex?A%3D%5Cfrac%7Be%5Ez-e%5E%7B-z%7D%7D%7Be%5Ez&plus;e%5E%7B-z%7D%7Dln%28%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Comega_%7Bi%7De%5E%7Bx_i%7D%29$" title="$A=-\ln (-k\sum _{i=1}^{n}\omega_{i}\mathrm{e}^{x_i})/k$" /></a> 

## Weights
In morphology, we need the structuring element acted as a mask, which is similar to the filter or kernel of convolution operation. We set all the structuring element to the size <a href="https://www.codecogs.com/eqnedit.php?latex=$3\times&space;3$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$3\times&space;3$" title="$3\times 3$" /></a>, and all the element <a href="https://www.codecogs.com/eqnedit.php?latex=$\omega_i$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$\omega_i$" title="$\omega_i$" /></a> will be in the range of <a href="https://www.codecogs.com/eqnedit.php?latex=$[0,1]$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$[0,1]$" title="$[0,1]$" /></a>. The structuring element will control the area of the input matrix we choose.

## Experiment
The first experiment will be a single dilation layer and a single erosion layer acted as we introduced, compared with the real dilation and erosion operation to see how well our formula approximate the dilation and erosion operation.  
The second experiment will construct a complete MorphNet, replace the convolutional layer of LeNet with dilation layer and erosion layer, training the MorphNet on MNIST dataset, compare the performance of the LeNet on the same dataset.