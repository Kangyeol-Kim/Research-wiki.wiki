### What?
* Semantic segmentation has to solve two problems: Semantics of image(finding objects in the images) and location of objects. Therefore, we have to consider global(for semantic) and local(for location) information of image. 

### How?
* Fully convolution network : Adapting pretrained classifier as feature extractor. And substitute last fully connected layers with fully convolution layers. We can simply think it as 1x1 kernels are used to predict classifier.
* Upsampling/deconvoultion : To reconstruct original sized segmentation maps, paper used upsampling technique like bilinear interpolation. They utilized various sized feature maps from pretrained layers.
* Meaning of different feature maps from high/low level layers:
  * High-level feature maps : small size(=coarse output=low resolution) but have more semantic meaning.
  * Low-level feature maps : Relatively big size(fine output=high resolution) but have little semantic meaning.