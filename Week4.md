# Overview
Fixed the un-modified function codes from last week to make it successfully read the Aptos dataset and do the second adaption training. Initial training tests were done without observing satisfactory improvements. Also added necessary codes to support the visualized learning process in Tensorboard. A detailed introduction would be listed below.
# Contents
**1. Updates: Fixed the image-loading function to adapt the inputs/outputs shape of the original ProtoNet model**
* Resized the read-in Aptos images (from 128\*128\*3 to 68\*68\*3) so that the loaded images have the same input shape as the old loaded TinyImageNet images. <br/>
* As original Aptos images have much larger sizes than TinyImageNet images, the loading mechanism was changed from "loading all images and then making subsets" to "making subsets of image_ids and then loading images" to shorten the loading time cost.<br/>
* Fixed bugs that cause the modified model not to be able to run under any specified training options.<br/>

**2. Initial Running Tests**<br/><br/>
Different training options were tested for adaption training after the model fixing process. Yet, the results did not reach a certain satisfaction as the training failed to show an improvement in accuracy as the process went and vacillated around 15-17% instead. Further model tuning would be attempted to develop the training optimisation.<br/>

**3. Tensorboard Implementation**<br/><br/>
The original code did not put much effort into supporting model visualization on Tensorboard. Hence, I created a repository called "graphs/" and generated a file writer to record the model accuracy for both 1st and 2nd task training. The accuracy results would be recorded as scalar tensors and available to be visualised in the Tensorboard. The entire ProtoNet model is also now available for being visualized by generating the event type file by the writer.
![alt text](https://github.com/AKI-maggie/adapted_deep_embeddings/blob/maggie/reports/2.png)<br/>
![alt text](https://github.com/AKI-maggie/adapted_deep_embeddings/blob/maggie/reports/3.png)<br/>

