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
Our DVC pipeline starts with a .zip file containing the dataset and a state.txt, a unique identifier automatically generated when the dataset is built or updated. The role of this file is to let DVC track it, rather than tracking all the single images, a really time consuming process that would considerably slow down the development phase.
The output of this stage is the state.txt file itself: if DVC notices any change in it, it will begin the next step.

### prepare

# Models