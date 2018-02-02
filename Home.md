# MorphNet
MorphNet is a neural network that involved with morphology operations, dilation, erosion, etc.
## Dilation layer
Dilation operation actually is maximum operation. However, max() function is not constant, so certainly not differential. Therefore, we cannot update the parameters with back propagation. Our goal is to construct a constant differential function to simulate the max() function.  
Below is our constructed max() function.  

<a href="https://www.codecogs.com/eqnedit.php?latex=$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}&plus;k\mathrm{e}^{x_2}&plus;...&plus;k\mathrm{e}^{x_n})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}&plus;k\mathrm{e}^{x_2}&plus;...&plus;k\mathrm{e}^{x_n})/k$" title="$F(x_1,x_2,...,x_n)=\ln(k\mathrm{e}^{x_1}+k\mathrm{e}^{x_2}+...+k\mathrm{e}^{x_n})/k$" /></a>  
## Erosion layer
Erosion layer is opposite to dilation layer, so we will use the function below:  

<a href="https://www.codecogs.com/eqnedit.php?latex=$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}&plus;k\mathrm{e}^{-x_2}&plus;...&plus;k\mathrm{e}^{-x_n})/k$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}&plus;k\mathrm{e}^{-x_2}&plus;...&plus;k\mathrm{e}^{-x_n})/k$" title="$G(x_1,x_2,...,x_n)=-\ln(k\mathrm{e}^{-x_1}+k\mathrm{e}^{-x_2}+...+k\mathrm{e}^{-x_n})/k$" /></a>
