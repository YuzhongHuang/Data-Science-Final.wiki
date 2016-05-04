# Project Story 1
### By Yuzhong Huang, Wilson Tang, Jay Woo

When we came together as a group, we were mainly interested in working with health care data and, more specifically, people’s electronic health records. Now that hospitals have begun to digitize all of their patients’ information, there are now huge databases that people are trying use to fuel innovative digital healthcare tools. However, due to strict governmental guidelines set by the Health Insurance Portability and Accountability Act (HIPAA), many EHRs are not publically available unless the data is completely anonymized. Though, after much searching online, we eventually discovered a Kaggle competition that neatly fell in line with the goals we set out to accomplish: [https://www.kaggle.com/c/pf2012-diabetes](https://www.kaggle.com/c/pf2012-diabetes).

![enter image description here](https://lh3.googleusercontent.com/-uVPqi_5Xkto/VwMEF2NRdQI/AAAAAAAAAgI/C4sah8uLd0cKRm5lidF0g4ykU0DWkG7nw/s0/image.png "image.png")

We initially set an extremely ambitious goal of creating an all encompassing diagnostic tool but quickly realized that it was out of scope. We decided to pick a single common diagnosis from our dataset and create a machine learning model using neural networks that would be able to identify/predict future patients of that category. First we focused on understanding our dataset:

Each file contains information about each patient’s transcript information (height, weight, BMI, age), diagnoses (heart attack, diabetes, etc.), medications, and more. Since the data originally came from an SQL server, information pertaining to each patient was scattered between several CSV files. Our first step, therefore, was to combine the data in a way that made sense to us and to the model that we intend on building in the future. We did so by looking at each individual and pulling together all of the transcripts and diagnoses that were attached to his/her patient ID.

![enter image description here](https://lh3.googleusercontent.com/-0W_z04KQE34/VwMERjmvCcI/AAAAAAAAAgQ/dPfAPmxlUbEDka-TS3NyN47QQBfMdBx7Q/s0/data_flow.png "data_flow.png")

Next, we focused on how to organize this data into features that we could feed into our network. After looking at the Kaggle competition winner for the diabetes prediction, we decided to also create new features. We focused on utilizing the diagnosis, medication, and background informations found within the EHR data. To extract more optimal features we decided on using both a feature learning neural network and to manually combine/re-code features (similar to a bag of words using diagnosis and features). In addition we began to look into visualizing the feature outputs from our feature learning neural network to better understand the relationships being identified by the network. 

After we decided what to do and how to do with the dataset, we moved on to implementing a feature learning network. We are using an autoencoder for feature learning by using the theano library. The autoencoder is not particularly hard to build, but we spend some time trying to incorporate the model with our dataset. We also tried to denoise the data by setting some features in inputs to be zero, to force the model to learn the relationship between the data instead of the idiosyncrasy of the train data.  

For our next phase we will attempt to get our first iteration of both the feature learning and model built and tested. We hope to then create visualizations of the model as informative tools and improve our model based on what we find. 


# Project Story 2

#### Yuzhong Huang, Jay Woo, Wilson Tang

## Overview

At the end of our last phase we were working on finishing our data exploration and reformating, feature learning neural network, feedforward prediction neural network, and visualizations of our feature learning model. During this phase, we built the feature learning systems, generated the learned features and recoded the icd-9 features. Right now, we are deploying the learned features to our prediction neural network to predict diabetes. 

## Data Exploration + Reformatting

After extensive exploration of the data, we found that the lab and medication data was too diverse and weakly linked to our patients to utilize in our project. We decided to exclude the two and focus on the ICD-9 codes and general information such as age, gender, weight, height and etc.

We tested 2 groupings for ICD-9 codes: 17 broad super-categories and 107 specific subcategories with our feature learning neural network (narrowing from 13,000 possible codes). 

We ended up deciding that 107 subcategories represented the ICD-9 data properly for our network.

## Feature Learning Neural Network

![enter image description here](https://lh3.googleusercontent.com/-aLe_ZPvqpN8/VxkWaV0IsuI/AAAAAAAAAgw/oPE6EU8aet41ltkh9zLWfSrwDCbG1SCbACLcB/s0/autoencoder.png "autoencoder.png")

The autoencoder is a special kind of neural network that effectively reduces the dimensionality of the input. For example, by reducing 6 features to 4 features and then reconstructing the 6 features from 4 features, the network is forced to combine dimensions that are highly related to each other. In this way, the network could potentially extract some important features out from the raw inputs. 

We built a single-layer, denoising autoencoder and ran a simple example on it by taking 27 features and outputting 22 learned features. Also, we added 30% noise by setting 30 percent of the input features to be 0. By doing that, the network cannot rely much on each individual features, since some of the features are not reliable. Instead, the network is forced to learn the relationships between features to predict the value of noise by using other values. 

We trained 100 epochs over our network and compared the reconstructed features with the original ones. The result is quite inspiring: the standard deviation of the 27 reconstructed features is about 0.04. Since all of the input features are normalized and are in range of 0 to 1. With a standard deviation of 0.04, the model is doing a good job reconstructing the 27 features from the 22 learned features. But we still need to test how good are the 22 features in representing the data with our prediction network. 

## Prediction Neural Network

![enter image description here](https://lh3.googleusercontent.com/-RMYxIditqtI/VxkWfqiDg1I/AAAAAAAAAg4/4sbdHwIk6x8TIuKPd4tc1KQXuN9w4WcnQCLcB/s0/neural_net.jpeg "neural_net.jpeg")

In order to predict which patients have diabetes, we trained a classic feed-forward neural network model on the medical record data. Each neuron in one layer is attached to everything in the next layer, such that the “activation energy” from an adjacent neuron propagates through the network. The neurons in the hidden layer(s) take in energy from all the preceding neurons, and if it reaches above a certain threshold, the node becomes activated. In the context of our dataset, we put in our features after putting them through the autoencoder. If the patient has diabetes, we would expect to see the output layer have a high value, and many of the hidden layer nodes would probably be activated. Otherwise, the output will be small.

We implemented the neural network using Theano’s multilayer perceptron tutorial. We noticed that the model had an incredibly low error rate, even with randomized weights, but this was most likely due to the fact that there weren’t a lot of patients who have diabetes in the dataset (less than 1%). In the future, we are considering predicting for a more prevalent condition like hypertension, which many more the patients in our dataset actually have.

## Plans for Final Phase 

Our next step would be compare the prediction result of learned features with prediction result of original features. After that, we will build a stacked denoising autoencoder that learns higher level features. We hope to synthesize our prediction system and make the model general that can take a target name, and the system will generates a model for predicting the given target. We would also like to get some visualizations made by the end of the project, so that we can present our work very cleanly. One of our options is to visualize one of the hidden layers in the neural network to see what the model weights more heavily. Since our dataset does not comprise of images, it may be more difficult to make a clean graph.
