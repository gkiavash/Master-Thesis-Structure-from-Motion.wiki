Here, a number of algorithms and tricks used in the papers are mentioned and described:

* **Siamese neural network:** encode the reference(e.g. fingerprint) input by layers with an increasing number of cells to extract deep features. Then, to match the new inputs, the new target input is passed through the nn. if the output is the same as the output of the reference input, then the target is matched
* **Depth map parameterization:** The image may have more than 100k pixels. In order to create a depth map, all of these pixels must have value as depth. Calculation depth for each pixel is hard. So, let's create a few arbitrary depth maps for the same image. Then, train a nn with the input of the arbitrary depth maps, and the output is the final main depth map. Actually, instead of predicting all pixels' depths, a neural network is learned to predict all pixels' depths. So, the number variables are decreased.

* **Feature Pyramids:** If there is a trade-off between using feature extraction and all pixels, generate a feature pyramid from each image to represent all pixels, like BA-Net

* **Residual Networks (ResNets):** https://towardsdatascience.com/residual-networks-resnets-cb474c7c834a