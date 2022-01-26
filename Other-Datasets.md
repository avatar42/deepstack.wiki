Note a lot of the datasets I've looked at are mainly images gathered from the web and Flikr that people took and posted so they might be of limited use for Blue Iris object detection. But if you have a limited set from your own cameras to work with they could improve that base set.

You might want to start with this [Introduction to YOLOv5 Object Detection with Tutorial](https://machinelearningknowledge.ai/introduction-to-yolov5-object-detection-with-tutorial/) to learn more about model performance to decide which you want to use. Default is yolov5m (medium) which is probably best for most Blue Iris setups.

# Lists and search engines
[Kaggle](https://www.kaggle.com/) is a good place to look for any other datasets you might want as many seem to list theirs there.

[Roboflow](https://public.roboflow.com/object-detection) another place where people list their datasets

[abhineet123/Deep-Learning-for-Tracking-and-Detection](https://github.com/abhineet123/Deep-Learning-for-Tracking-and-Detection#dataset_s_) Has a list of datasets by categories.

# Animals
## [iWildcam](https://github.com/visipedia/iwildcam_comp#data)
Actually links to multiple datasets. Huge number of images but they are from all over the world, many have no animal even in them and the mapping info is pretty much useless so filtering will probably manual to create a set for training. For more info see [Kaggle YOLO V5 Animal Detection](https://www.kaggle.com/uncletito727/yolo-v5-animal-detection/data)

## [Kaggle Monkey, Cat and Dog Detection](https://www.kaggle.com/tarunbisht11/yolo-animal-detection-small)
520 images of 3 classes. Appears to be mainly close ups. Mapping files are in Pascal VOC / XML format which will need converting.

## [The Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/)
37 category pet dataset with roughly 200 images for each class. The images have a large variations in scale, pose and lighting. All images have an associated ground truth annotation of breed, head ROI, and pixel level trimap segmentation.

# Birds
## [Caltech-UCSD Birds-200-2011](http://www.vision.caltech.edu/visipedia/CUB-200-2011.html)
11,788 of 200 classes

## [ yolov3 for bird detection](https://drive.google.com/file/d/16IQjiGu-jl2oTqr5wsp9MmJxtQiuyIWq/edit)
[github repo with info about dataset](https://github.com/xmba15/yolov3_pytorch)

2349 total bird images. But all the objects are mapped to the one class, bird, and mapping files are in json format that needs converting. See [issue 3](https://github.com/avatar42/deepstack/issues/3)

# License plates
## [Kaggle us-license-plates](https://www.kaggle.com/tolgadincer/us-license-plates)
4463 images in folders by state. The only mapping data is a csv file mapping file names to state. And the images are cropped close to the plates.

## [Roboflow license plates us eu](https://public.roboflow.com/object-detection/license-plates-us-eu/3/images/2e4bfdef8ff7d2c5a6ace544622b8dce)
Only 350 images from all over the world so fairly generic but can download in many formats.

# Logos
## [Open logo](https://hangsu0730.github.io/qmul-openlogo/)
The set the [DeepStack_OpenLogo](https://github.com/OlafenwaMoses/DeepStack_OpenLogo) model was trained with. ***Note pretrained model appears to be a yolov5x model***

27,083 total images for 353 classes.

Has links to other datasets but some are gone or moved.

# General
## [Exclusively-Dark-Image-Dataset](https://github.com/cs-chan/Exclusively-Dark-Image-Dataset/tree/master/Dataset)
The dataset the [dark model](https://github.com/OlafenwaMoses/DeepStack_ExDark) was trained with. ***Note pretrained model appears to be a yolov5l model***

7,363 low-light images for 12 object classes but in folders by object type without mapping files.

# Fire
See [Convert And Merge](https://github.com/avatar42/deepstack/wiki/ConvertAndMerge) my experience trying to merge some of these datasets

## [FireNet](https://github.com/OlafenwaMoses/FireNET)
502 images for one class, fire. All types from people lighting cigarettes to house fires. A lot are vehicle files.

All the mapping files are in Pascal VOC / XML format which will need converting. See [issue 5](https://github.com/avatar42/deepstack/issues/5)

![sample images](./FireNET.samples.png)

## [Kaggle Fire and Smoke Dataset](https://www.kaggle.com/dataclusterlabs/fire-and-smoke-dataset)
Only 100 unmapped image sample of the full dataset which is available upon request. But looks useful for spotting small close fires or from a tower cam which is what I want.

![image samples](./fire-and-smoke-dataset.sample.png)

## [Kaggle Forest Fire](https://www.kaggle.com/kutaykutlu/forest-fire)
14671 jpg and 1094 png images of smoke and fire that look perfect for my needs from the examples though there is no mapping data so will need mostly manually labeled. On closer examination it appears almost all of the smoke training images are sequential frame grabs with smoke plumes [Photoshopped](https://www.yourdictionary.com/photoshopped) in. This is because it is for TensorFlow training, not YOLO. 

![Sample of smoke training images](./forest-fire.train.samples.png)

![Sample of smoke test images](./forest-fire.test.samples.png)

## [Kaggle FIRE Dataset](https://www.kaggle.com/phylake1337/fire-dataset)
755 Mainly outdoor-fire images and 244 non-fire images for computer vision tasks. Mainly large fires close up. 

These looked possibly useful for fire detection from security cams.

![sample of usable train images](fire-dataset.tried.png)

Note one image in "non-fire" is of a fire. Most are forest shots. Many with people and a few with smoke.

![sample of people images](fire-dataset.people.png)

## [Kaggle WildFire-Smoke-Dataset-Yolo](https://www.kaggle.com/ahemateja19bec1025/wildfiresmokedatasetyolo)
736 tower cam images in labeled yolov5 format classes are

ID | Class
------------- |-------------
0|Not a wildFire
1|WildFire


All images of just smoke from fires so you probably would want to rename the "Not a wildFire" class "smoke" and drop class "Wildfire". Also the test images do not all pass a model trained on their training images. See [Convert And Merge](https://github.com/avatar42/deepstack/wiki/ConvertAndMerge) for more details.

![sample of train images](./WildFire_Smoke_Dataset_YOLO.train.png)

![test images](./WildFire_Smoke_Dataset_YOLO.test.png)

## [Experimentally Defined Convolutional Neural Network Architecture Variants for Non-temporal Real-time Fire Detection](https://github.com/tobybreckon/fire-detection-cnn)
Not useful for Blue Iris + DeepStack training but an interesting read on where things are going with the use of super pixels.