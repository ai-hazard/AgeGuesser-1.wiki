# Data
DVC has been adopted to version our data.

## Age Estimation
* 2GB in size
* 200k images

## Face Detection
* 
* 

## Pipeline
### extract
Our DVC pipeline starts with a .zip file containing the dataset and a state.txt, a UID automatically generated when the dataset is built or updated. The role of this file is to let DVC track it, rather than tracking all the single images, a really time consuming process that would considerably slow down the development phase.
The **output** of this stage is the state.txt file itself: if DVC notices any change in it, it will begin the next step.

### validate
The dataset, that is now being extracted, is validated using great expectations.
The **output** of this stage is a valid_state.txt file, containing the status of the validation for the given dataset.

### prepare
The dataset, that is now being extracted and validated, is split into train, validation and test sets, according to some ratio specified in the config file. 
The **outputs** of this stage are three .txt files (train.txt, validation.txt and test.txt), each of them containing the file names of each split.

### train
Training can now be performed. 
Batch size, number of epochs and learning rate can be set by the user in the configuration file.
The **outputs** of this stage are the two best models generated during the training and validation steps.

### test
The best model is used to evaluate the performance on the test set. 
Metrics are collected in a test.json file.

# Experiments
Even though we have tried the DVC experiments feature, we have decided to stick with MLFlow due to its easy-to-use python interface and integration with cloud services, like Databricks.

<p align="center">

<a href="https://postimg.cc/xqfvTzyQ"><img src="https://i.postimg.cc/QN50mgFF/agmlflow.png" alt="agmlflow" border="0"></a>
</p>
<p align="center">
<a href="https://postimg.cc/RqYLs0Kz"><img src="https://i.postimg.cc/vHY2mgmD/agmlflowcomp.png" alt="agmlflowcomp" border="0"></a>
</p>

# Models
Our models are tracked by DVC in development, saved remotely on Google Drive, then are pushed to a remote storage server when ready to be used in production.
In order to let them be tracked down to an experiment, they are renamed in order to contain the id of the associated MLFlow experiment run.