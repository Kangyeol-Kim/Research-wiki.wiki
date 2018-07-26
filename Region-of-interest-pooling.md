### Object Detection problem

General pipeline of object detection problem is as follow:

<p align='center'>
<a href="https://imgur.com/XlasglU"><img src="https://i.imgur.com/XlasglU.png" title="source: imgur.com" /></a>
</p>

The problem of this structure is speed. Due to the number of Region of interest and size of proposals are slightly different, we cannot train fast and properly.

### Region of interest pooling

Proposed in [Fast R-CNN](https://arxiv.org/abs/1504.08083), region of interest pooling speed up object detection task.

1. (INPUT) A fixed size feature map + N x 5 matrix(N-number of region proposals, 1-image index, 2~5-coordinates of the top left and bottom right)

2. Dividing the region proposal into equal-sized sections (the number of which is the same as the dimension of the output) (e.g.divide region proposal into 2 x 2 if the size of pre-defined output is 2 x 2)

3. Finding the largest value in each section

4. Copying these max values to the output buffer

5. (OUTPUT) Pre-defined size feature maps (e.g. 2 x 2)

### Example

condition : Predefined output size = 2 x 2 / Region proposal = (0, 3), (7, 8)

<p align='center'>
<a href="https://imgur.com/6nW5iad"><img src="https://i.imgur.com/6nW5iad.gif" title="source: imgur.com" /></a>
</p>