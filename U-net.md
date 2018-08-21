## What?
* Strong use of data augmentation to use the available annotated samples more efficiently.
* Fast enough to cover large size images i.e. 512 x 512

## Why?
* Old method is quite slow
* There is a trade-off between localization accuracy and the use of context (Larger patches require more *max-pooling layers that reduce the localization accuracy*, while *small patches allow the network see only little context*)

## How?
* **Fully convolution network(FCN)**
* For localizing, high resolution features from the contracting path are combined with the upsampled output.=> propagate context information to higher resolution layers. 
* **Overlap-tile strategy**, the missing context is extrapolated by mirroring the input image.
* Data augmentation for learning invariance.

## Network Architecture
[pic]