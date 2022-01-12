# [DeepStack](https://deepstack.cc/) config 
Adjust options and tests to run as needed.

## Installing needed packages
See [my DeepStack training](https://securitycam101.rmrr42.com/2021/12/deepstack-training.html) post for details about sorting out how to get set up with the right matching package versions.

## Run DeepStack with Docker pulling new image if needed.
### Linux
**docker run -e VISION-FACE=True -e VISION-DETECTION=True -e VISION-SCENE=True -v localstorage:/datastore -e MODE=Medium -v /deepstack/mymodels:/modelstore/detection -v /deepstack/myfaces:/DeepStack/Faces --name DSfaces -p 82:5000 deepquestai/deepstack**
### Windows
**docker run -e VISION-FACE=True -e VISION-DETECTION=True -e VISION-SCENE=True -v localstorage:/datastore -e MODE=Medium -v C:\DeepStack\MyModels:/modelstore/detection -v C:\DeepStack/myfaces:/DeepStack/Faces -p 82:5000 deepquestai/deepstack**

Options are:
Option       | Means  
------------- |-------------
**-e VISION-FACE=True** | Do face detection
**-e VISION-DETECTION=True** | Do object detection
**-e VISION-SCENE=True** | Do scene detection
**-e MODE=Medium** | Mode to run in. Same as Blue Iris options (High/Medium/Low)
**-v /deepstack/mymodels:/modelstore/detection** | Where custom models are. Note maps local path outside of Docker **/deepstack/mymodels** to container path **/modelstore/detection**
**-v /deepstack/myfaces:/DeepStack/Faces** | Where known faces images are. Note maps local path outside of Docker
**-v localstorage:/datastore** | This specifies the local volume where DeepStack will store all temp data. Note maps local path in user space outside of Docker
**--name DSfaces** | Name to use to interact with image. Random name is assigned if not given. Note will fail it image with that name already exists on your system.
**-p 82:5000** | External port:internal one. Internal is always 5000 and 82 is assumed external port by BI.
**deepquestai/deepstack** | Name of cloud image to use.
**--gpus all deepquestai/deepstack:gpu** | If using the gpu version you will want to use.

## Windows local
**deepstack --VISION-FACE True --VISION-DETECTION True --VISION-SCENE True --MODE Medium --MODELSTORE-DETECTION "c:/DeepStack/MyModels" -PORT 82**

Get install from [here](https://docs.deepstack.cc/index.html#installation-guide-for-cpu-version) and put all the custom models in c:\DeepStack\MyModels

# Last tested on setup

DeepStack: Version 2021.09.01 with these APIs enabled

/v1/vision/custom/actionnetv2

/v1/vision/custom/dark
 
/v1/vision/custom/licence-plate

/v1/vision/custom/openlogo

/v1/vision/face

/v1/vision/face/recognize

/v1/vision/face/register

/v1/vision/face/match

/v1/vision/face/list

/v1/vision/face/delete (not tested yet)

/v1/vision/detection

/v1/vision/scene

/v1/backup

/v1/restore (not tested yet)

## For further help/info [see this debug guide](https://securitycam101.rmrr42.com/2021/10/quick-blue-iris-with-deepstack-debug.html)

# My file structure
Is a top level folder (DeepStackWS in my case) with the repos underneath. So it would look something like this

![My file structure](https://raw.githubusercontent.com/wiki/avatar42/deepstack/Screenshot%202022-01-10%20161706.png)

## Repos
[deepstack-trainer](https://github.com/johnolafenwa/deepstack-trainer)

[My DeepStack Utils](https://github.com/avatar42/deepstack)

[RMRR.model](https://github.com/avatar42/RMRR.model)

[labelImg](https://github.com/tzutalin/labelImg) For details see [labeling data for object detection yolo](https://medium.com/nerd-for-tech/labeling-data-for-object-detection-yolo-5a4fa4f05844)

# Configuration options for DeepStack utils in [config.py](https://github.com/avatar42/deepstack/blob/main/config.py)
Set these values as needed / to match your setup.

## Base URL of your DeepStack server
dsUrl = "http://localhost:82/"
## Mode DeepStack started with -e MODE=Medium or -e MODE=High
mode = "Medium" 
## Where images to test with are located
imgPath = "test.imgs/"
## Where to save debug images of from tests 
debugPath = "debug.pics/"
## Path to labeled training pics.
trainPath = "../RMRR.model/train/"
## Unlabeled / new files to label and add folder
newPicPath = "new/"
## Name of trained set model. 
Usually the same as the name of the pt file.
RMRR is mine from the data in the checked in the [RMRR.model](https://github.com/avatar42/RMRR.model) train folder. 
trainedName = "RMRR" 
## Folder where images with found objects and their mapping files are put by [quickLabel](https://github.com/avatar42/deepstack/blob/main/quickLabel.py) and read by [chkClasses](https://github.com/avatar42/deepstack/blob/main/chkClasses.py)
labeled = "labeled/"
## Folder where images with no found objects are put by [quickLabel](https://github.com/avatar42/deepstack/blob/main/quickLabel.py) and read by [chkClasses](https://github.com/avatar42/deepstack/blob/main/chkClasses.py)
unlabeled = "unlabeled/"

## Output debug info Y,N
debugPrintOn = "N"
## If Y saves debug images to compare between expected and found objects for mismatches.
saveDebugPics = "Y"
## Y=Fail on error, N=Just warn on error
failOnError = "Y"

## Supported images suffixes to look for in folders
includedExts = ['jpg', 'webp', 'bmp', 'png', 'gif']

## Installed models to use to find objects
detection is the built in model

[openlogo custom model](https://github.com/OlafenwaMoses/DeepStack_OpenLogo).

[licence-plate custom model](https://github.com/odd86/deepstack_licenceplate_model).

[dark custom model](https://github.com/OlafenwaMoses/DeepStack_ExDark).

[actionnetv2 custom model](https://github.com/OlafenwaMoses/DeepStack_ActionNET).

tests2Run = ["detection", "custom/openlogo", "custom/licence-plate", "custom/dark", "custom/actionnetv2"] 


#Yolo Format:
<object-class> <x> <y> <width> <height>

In the above,

object-class is class_id, not name. The ID is the line number of the class in the classes.txt file, starting with 0.

x is the x-axis center of the object in pixels / image width in pixels. Like % from left

y is the y-axis center of the object in pixels / image height in pixels. Like % from top

width is the width of an object / image width in pixels. Like % of frame

height is the height of an object / image height in pixels. Like %  of frame

![xy image](https://blog.paperspace.com/content/images/size/w1000/2021/03/image-25.png)

For a deep dive look at [Collect and Label Images to Train a YOLOv5 Object Detection Model in PyTorch](https://wandb.ai/onlineinference/YOLO/reports/Collect-and-Label-Images-to-Train-a-YOLOv5-Object-Detection-Model-in-PyTorch--VmlldzoxMzQxODc3) and [How to Train YOLO v5 on a Custom Dataset](https://blog.paperspace.com/train-yolov5-custom-data/)

# Other datasets you may be interested in
## [iWildcam](https://github.com/visipedia/iwildcam_comp#data)
Actually links to multiple datasets. Huge number of images but they are from all over the world, many have no animal even in them and the mapping info is pretty much useless so filtering will probably manual to create a set for training. For more info see [Kaggle YOLO V5 Animal Detection](https://www.kaggle.com/uncletito727/yolo-v5-animal-detection/data)

## [Kaggle Monkey, Cat and Dog Detection](https://www.kaggle.com/tarunbisht11/yolo-animal-detection-small)
520 images of 3 classes. Appears to be mainly close ups. Mapping files are in Pascal VOC / XML format which will need converting.

## [The Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)
37 category pet dataset with roughly 200 images for each class. The images have a large variations in scale, pose and lighting. All images have an associated ground truth annotation of breed, head ROI, and pixel level trimap segmentation.

## [ yolov3 for bird detection](https://drive.google.com/file/d/16IQjiGu-jl2oTqr5wsp9MmJxtQiuyIWq/edit)
[github repo with info about dataset](https://github.com/xmba15/yolov3_pytorch)

2349 total bird images. But all the objects are mapped to the one class, bird, and mapping files are in json format that needs converting. See [issue 3](https://github.com/avatar42/deepstack/issues/3)

## [Kaggle us-license-plates](https://www.kaggle.com/tolgadincer/us-license-plates)
4463 images in folders by state. The only mapping data is a csv file mapping file names to state. And the images are cropped close to the plates.

## [Roboflow license plates us eu](https://public.roboflow.com/object-detection/license-plates-us-eu/3/images/2e4bfdef8ff7d2c5a6ace544622b8dce)
Only 350 images from all over the world so fairly generic but can download in many formats.

## [Open logo](https://hangsu0730.github.io/qmul-openlogo/)
The set the [DeepStack_OpenLogo](https://github.com/OlafenwaMoses/DeepStack_OpenLogo) model was trained with.

27,083 total images for 353 classes.

Has links to other datasets but some are gone or moved.

## [Exclusively-Dark-Image-Dataset](https://github.com/cs-chan/Exclusively-Dark-Image-Dataset/tree/master/Dataset)
The dataset the [dark model](https://github.com/OlafenwaMoses/DeepStack_ExDark) was trained with.

7,363 low-light images for 12 object classes but in folders by object type without mapping files.

## [FireNet](https://github.com/OlafenwaMoses/FireNET)
502 images for one class, fire.

All the mapping files are in Pascal VOC / XML format which will need converting. See [issue 5](https://github.com/avatar42/deepstack/issues/5)

