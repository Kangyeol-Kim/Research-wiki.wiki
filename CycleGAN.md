## What?

* Training Details
   * Generator G
      * U-Net, conserve detail / but fully dependency onto skip connections
      * ResNet
   * Vanishing Gradient problem
      * Least square GANs (D_Y(y)-1)^2 / (D_Y(G(x))-0)^2
   * Use identity Loss (얼룩말 -> G -> 얼룩말)
   * Unstable trainging
      * Ensemble Discriminator
      * Replay buffer-이전에 G가 만들어놨던 사진들을 D를 통해서 다시 학습(Recommended)
   * Number of Data ?
       * 1000장  



