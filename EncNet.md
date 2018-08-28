## What?
* Recent work used dilated/atrous convolution strategy to produce dense predictions from pre-trained networks. However this strategy also isolates the pixels from the global scene context, leading to misclassified pixels. 
* Enlarging receptive field strategy was also adapted to keep up global information at multi-scale manner. For example, PSPNet, Deeplab-v2 ~
* In these methods, the context representations are not explicit, leading to the question: *Is capturing contextual information the same as increasing the receptive field size?* ==> How about utilize category information in scene?

## How?
**[Context Encoding Module]**
* Extracted feature maps from pre-trained model are encoded by *Deep TEN: Texture Encoding Network* to capture the feature statistics as a global semantic context.
* And then we predict scaling factors of featuremaps as a feedback loop to emphasize or de-emphasize class-dependent featuremaps (similar idea to SE-net) <br/>

**[Semantic Encoding Loss]**
* Forcing the network to understand the global semantic information.
* The global semantic context vector is also used to make individual predictions for the presences of object categories in the scene and learn with binary cross entropy loss.
* Auxiliary SE-loss is used as an additional regularization

[img]

## Conclusion
* A context encoding module, which selectively highlights the class-dependent featuremap and simplifies the problem for the network 



