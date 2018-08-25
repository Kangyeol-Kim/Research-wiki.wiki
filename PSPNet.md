## What?
* FCN based models have trouble with diverse scenes and unrestricted vocabulary and similar appearance of objects because of lack of suitable strategy to utilize global scene category clues
* More specifically, there are 3 problems with the existing methods. 
  * **Mismatched Relationship** - Like classifying objects in a river by car, FCN classified objects through their appearances without considering contextual information
  * **Confusion Categories** - FCN cannot distinguish difference between similar objects like building and skyscraper
  * **Inconspicuous Classes** - Because of limited sized receptive fields, prediction result of FCN is sometimes discontinuous. That is, FCN can see only limited area via fixed sized receptive fields

## How?
* Pyramid pooling module provides global context information along with sub-region context.
* The global context information is given by feature maps extracted by ResNet-101. Sub-region context is given by various sized receptive fields on the top of the feature maps.
* We can balance global and local information via channel ratio. In this paper, ratio between global and local features is 1:1

[[https://github.com/Kangyeol-Kim/Research-wiki/blob/master/asset/pspnet_1.PNG]]

## Other?
* They trained ResNet-101 with auxiliary loss in the middle of residual block.
* There are some issues about the kernel size in pyramid pooling module and pooling type (Max pooling / Average pooling)

## So what?

## Experiment
 