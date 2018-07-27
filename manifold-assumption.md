### Manifold Learning

 Manifold Learning methods is that in many (or most real world) datasets, although points might be in a  high dimensional space(e.g. image 128 x 128), they might actually reside on a lower  dimensional manifold (1-d 100 vector can represent a image if vector passes proper function).

<p align='center'>
<a href="https://imgur.com/ZbUZi3Y"><img src="https://i.imgur.com/ZbUZi3Y.png" title="source: imgur.com" /></a>
</p>

Learning manifold is equal to learning local patch of manifold. Suppose we have to learn number 4 and we want to represent 4 as two dimensional vectors. General way to solve this task is construct auto-encoder where encoder compresses image into two dimensional vector at bottleneck part. We can learn rotation transformation and shrinking factor as an one patch. In this case, the manifold is assumed to be locally smooth, therefore it can be approximated by linear patches.

<p align='center'>
<a href="https://imgur.com/SdRNOis"><img src="https://i.imgur.com/SdRNOis.png" title="source: imgur.com" /></a>
</p>

Now suppose the underlying manifold is highly curved, then the number of patches that you might need can possibly be exponentially higher (with respect to the manifold dimension). A highly curved manifold corresponds to a large number of variations in the data(Complex space).

### Limitation

<p align='center'>
<a href="https://imgur.com/ZCJKT15"><img src="https://i.imgur.com/ZCJKT15.png" title="source: imgur.com" /></a>
</p>

For complicated tasks such as in Computer Vision, the data manifold might be arbitrarily complicated and hence Manifold Learning might not be able to get good performance with the kind of data sets available.


