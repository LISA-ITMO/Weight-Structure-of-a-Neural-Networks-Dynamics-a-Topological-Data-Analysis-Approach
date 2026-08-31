# Weight-Structure-of-a-Neural-Networks-Dynamics-a-Topological-Data-Analysis-Approach

## Appendix A. Experimental setup description

### Datasets description
Regresion task: 
- Bike Hiring - forecasting the demand for bicycle rentals, 16 features and 17379 elements;
- California Housing - similar to Boston Housing, forecasting housing prices, but with a bigger amount of data, 8 features and 20433 elements;
- Online News Popularity - forecasting the number of publications on social media, 58 features and 39644 elements;
- New York City Airbnb - describing Airbnb listing activity in New York, 12 features and 16102 elements.

Classification task:
- MNIST - handwritten numbers, 28x28 pixels, 10 classes, a classic dataset of images, which can also be used as vector features for MLP, 60000 train elements and 10000 test elements;
- CIFAR-10 - small color images of objects, 32x32 pixels, 10 classes, also usable as vector features for MLP;
- Conversion rate dataset - contains information about users’ activity on the website, 5 features and 100000 elements. 


### Table A.1 - Main hyperparameters for MLP models
| Dataset name | Number of layers | Number of neurons in each layer | Learning rate | Batch size |
|:------------:|:----------------:|:-------------------------------:|:-------------:|:----------:|
| Bike Hiring | 4 | 400 | $10^{-4}$ | 64 |
| California Housing | 3 | 200 | $10^{-4}$ | 64 |
| Online News Popularity | 4 | 120 | $10^{-6}$ | 16 |
| New York City Airbnb | 3 | 150 | $10^{-3}$ | 64 |
| Conversion rate | 4 | 150 | $10^{-4}$ | 64 |
| MNIST | 5 | 512 | $10^{-3}$ | 64 |
| CIFAR-10 | 5 | 1024 | $10^{-4}$ | 32 | 


## Appendix B. Relationship between topological descriptors and model performance 

The final part of the analysis focused on the relationship between the topology of the weight space and the predictive performance of the models. No consistent evolutionary pattern was identified for either mean lifetime or normalized persistent entropy when the neural network was considered as a single point cloud (Figure 8 and Figure A.8 of Appendix A) rather than as a collection of individual layers. This observation holds for both tabular and image datasets, suggesting that the absence of a clear relationship is independent of the data modality. These results suggest that analyzing the neural network as a single point cloud obscures the layer-specific topological transformations that occur during learning.

|![Figure B.1](./figures/figure8.jpeg)|
|:--:|
|*Figure B.1 – Normalized persistent entropy over epochs for a) Bike, b) California, c) MNIST and d) CIFAR-10*|

Unlike the above descriptors, LMN exhibited a consistent layer-wise evolution throughout training (Figures 9 and A.9). Namely, the last hidden layer remained clearly separated from the others, especially for networks trained on tabular datasets. Image datasets demonstrated substantially larger fluctuations, indicating a more complex evolution of the weight space during optimization. This suggests that learning from image data may require a more substantial topological reorganization of the weight space than learning from tabular data.
This may imply that the final hidden layer is primarily responsible for adapting the learned representation to the available amount of training data.

|![Figure B.2](./figures/figure9.jpeg)|
|:--:|
|*Figure B.2 – LMN per layers over epochs for a) Bike, b) California, c) MNIST and d) CIFAR-10 datasets*|

In contrast to the layer-wise descriptors, AWLS and PMag demonstrate a remarkably consistent behavior across all considered datasets (Figures 10 and A.10). Both metrics increase monotonically throughout training, indicating a gradual accumulation of persistent geometric structures in the neural network weight space. This behavior is consistent with the progressive organization of the learned representations during optimization. The increase of AWLS reflects the growing persistence of topological structures, whereas the simultaneous increase of PMag indicates a progressively richer geometric organization of the weight space.

|![Figure B.3](./figures/figure10.jpeg)|
|:--:|
|*Figure B.3 – AWLS and PMag over epochs for a) Bike, b) California, c) MNIST and d) CIFAR-10 datasets*|

Overall, the obtained results demonstrated that the relationship between topology and model performance strongly depends on the level of analysis. Global topological descriptors computed for the entire weight space revealed little correspondence with the predictive quality of the models. In particular, layer-by-layer analysis showed that (i) the temporal evolution of the topology is determined by the data modality: tabular datasets provide almost stationary indicators, while image data undergo a long reorganization with a pronounced peak around the fifth epoch for CIFAR-10; (ii) the last hidden layer consistently forms a separate data area and its trajectory in all sample sizes acts as a bottleneck for representation; (iii) linear mapping number remains virtually uncharged with the size of the training set, while the -weighted lifetime sums increase monotonically with increasing data volume, as opposed to a positive magnitude values that show fluctuations characteristic of a particular data set; and (iv) layer averaging cancels the above signals. Since the early and late layers often show opposite trends, this hides a predictive relationship that is easily accessible at the level degree.


## Appendix C. Additional figures to parts 3.1 and 3.2

Here and below subplot (a) corresponds to Online News Popularity dataset, (b) to New York City Airbnb and (c) to Conversion. 

|![Figure C.1](./figures/figure11.jpeg)|
|:--:| 
|*Figure C.1 – Quality metrics (SMAPE and f1 score) over epochs for a) News, b) NYC and c) Conversion*|

|![Figure C.2](./figures/figure12.jpeg)|
|:--:|
|*Figure C.2 – Homologies mean lifetimes (H0 and H1) over epochs for a) News, b) NYC and c) Conversion*|
 
|![Figure C.3](./figures/figure13.jpeg)|
|:--:|
|*Figure C.3 – Normalized persistent entropy (H0 and H1) over epochs for a) News, b) NYC and c) Conversion*|
 
|![Figure C.4](./figures/figure14.jpeg)|
|:--:|
|*Figure C.4 – Homology mean lifetime over training samples for a) News, b) NYC and c) Conversion*|
 
|![Figure C.5](./figures/figure15.jpeg)|
|:--:|
|*Figure C.5 – Normalized persistent entropy over training samples for a) News, b) NYC and c) Conversion*|
 
|![Figure C.6](./figures/figure16.jpeg)|
|:--:|
|*Figure C.6 – LMN and quality metrics over training samples for a) News, b) NYC and c) Conversion*|
 
|![Figure C.7](./figures/figure17.jpeg)|
|:--:|
|*Figure C.7 – AWLS and PMag over training samples for a) News, b) NYC and c) Conversion*|
 
|![Figure C.8](./figures/figure18.jpeg)|
|:--:|
|*Figure C.8 – Normalized persistent entropy over epochs for a) News, b) NYC and c) Conversion*|
 
|![Figure C.9](./figures/figure19.jpeg)|
|:--:|
Figure C.9 – LMN per layers over epochs for a) News, b) NYC and c) Conversion

|![Figure C.10](./figures/figure20.jpeg)|
|:--:| 
|*Figure C.10 – AWLS and PMag over epochs for a) News, b) NYC and c) Conversion*|
