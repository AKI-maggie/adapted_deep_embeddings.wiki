# Overview
Reconstructed the image loading functions for both TinyImageNet and Aptos datasets, and the model building+training functions for Adaptive Proto Net. Redefined the detailed configurations for every experimental training process. Some of them were carried out and the results were collected in an excel file. The details of the updates are listed below. 

# Contents
The progress till last week pointed out a problem that the current training model could not appropriately learn from the target source data during the second training task, even when the target source was assigned to be only the mixture of a class from Aptos and a class from TinyImageNet (i.e. now the model should be able to easily differentiate from the two extracted classes). This led to the doubts of whether the data loading function or second task training process is working correctly. Hence, heavy modifications and case testings were done to reconstruct the model and ensure the learning validity.<br/><br/>
**1. Data loading functions:**<br/><br/>
The entire data image reading function was re-implemented and now supports：
1. Old Single Task Training<br/>
2. Old First and second task training both using Tiny ImageNet<br/> 
3. First task training using Tiny ImageNet, and Second task training using Aptos(with all 5 classes)<br/> 
4. First task training using Tony ImageNet, and Second task training using one class from Aptos and one from TinyImageNet.<br/>

Since the old code had a really unfriendly structure/function design for open coding, which caused a struggling coding and debugging environment for training with Aptos, most of the codes relating to TinyImageNet-base training (but still using the same algorithms) were re-constructed to do the new rounds of testing. All four types of data reading were all tested and proved to work for adaptive model training. 

**2. Model building/training functions:**<br/><br/>
With a much clearer coding structure, the model building + training functions were quickly re-established and the newly implemented model started to learn and reached a pretty high learning accuracy after 10000 episodes during the training process, even though the final general testing accuracy failed to reach a satisfaction. Detailed test results could be checked in the Excel file "learning_process.xml" in the directory of “./reports/” under “Maggie” branch. 

**3. Problem reviews:**<br/><br/>
During the function re-implementation, it could be deducted that the reason why the old model always failed to get any learning progress for the second task learning in the past two weeks was that there was a disconnection between the adaptive-training-use model structure with the parameters trained in the first task training. The appended codes towards the original project failed to be appropriately embedded into the old structure. Re-constructing the entire model helped me find this issue.

**4. New training configuration introduction:**<br/><br/>
The following combinations of training configurations would be tested out under the new model building/training environment.

|                     |                 |    Source Data Set    |                      | Target Data Set         |                       |                      |
|---------------------|-----------------|-----------------------|----------------------|-------------------------|-----------------------|----------------------|
|                     |    n            |    Train Size (T)     |    Valid Size (V)    |    k                    |    Train Size (T2)    |    Test Size (V2)    |
|    Tiny ImageNet    |    {5,10,50}    |    350n               |    200n              |    /                    |    /                  |    /                 |
|    Aptos            |    {5}          |    /                  |    /                 |    {1,10,50,100,300}    |    kn                 |    n(300-k)          |