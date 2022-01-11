This process should speed up labeling objects in pics quite a bit. And allow you to to train your custom model with only the objects from other custom models you care about and name them how you wish. In most cases you should be able to just change the object name for any that are wrong. Pics and mapping files are copied to folder named by the variable [labeled](https://github.com/avatar42/deepstack/blob/main/config.py) for review. If no objects were found they are copied to a folder named by the variable [unlabeled](https://github.com/avatar42/deepstack/blob/main/config.py) for manual processing. If a pic already exists in **[trainPath](https://github.com/avatar42/deepstack/blob/main/config.py)** then it is ignored.

## Steps
1. Add new pics to the folder **[newPicPath](https://github.com/avatar42/deepstack/blob/main/config.py)** is pointed at.

1. Copy classes.txt in **[trainPath](https://github.com/avatar42/deepstack/blob/main/config.py)** to **[labeled](https://github.com/avatar42/deepstack/blob/main/config.py)**

1. Edit the classes.txt in **[labeled](https://github.com/avatar42/deepstack/blob/main/config.py)** as needed to have all the object names the model should be trained with. 
***Note [quickLabel](https://github.com/avatar42/deepstack/blob/main/quickLabel.py) will add any names returned not already in classes.txt. If adding to existing model you need to keep the order and placement at top of any objects in classes.txt before editing or you will invalidate previously done mapping files.***

1. Run **python [quickLabel.py](https://github.com/avatar42/deepstack/blob/main/quickLabel.py)** ***Note if not adding any new classes you may wish run with [tests2Run](https://github.com/avatar42/deepstack/blob/main/config.py) = ["custom/"+[trainedName](https://github.com/avatar42/deepstack/blob/main/config.py)] to have less to correct in the results.***

1. If not already done, clone [labelImg](https://github.com/tzutalin/labelImg) to ..\labelImg.

1. Run [labelImg](https://github.com/tzutalin/labelImg) 

1. Set Change Save Folder to **[labeled](https://github.com/avatar42/deepstack/blob/main/config.py)**

1. Open **[labeled](https://github.com/avatar42/deepstack/blob/main/config.py)** folder

1. Check each labeled object in each image to verify and adjust labels as needed. (Should mainly be removing dups and changing label names on some discovered objects.

1. Open **[unlabeled](https://github.com/avatar42/deepstack/blob/main/config.py)** folder (assuming there are files in there)

1. Add labeled objects in each image as needed. Remove images if does not contain any training objects

1. Run **python [chkClasses.py](https://github.com/avatar42/deepstack/blob/main/chkClasses.py)** to see how many examples each class has to train with. 

1. Run **python [chkClasses.py](https://github.com/avatar42/deepstack/blob/main/chkClasses.py) X** where X is the minimum number of required matches. As in  **python [chkClasses.py](https://github.com/avatar42/deepstack/blob/main/chkClasses.py) 2** would only keep classes and move training files if there are at least 2 training examples. Mapping class numbers updated in mapping files before being moved. Run **python [chkClasses.py](https://github.com/avatar42/deepstack/blob/main/chkClasses.py) -h** for more details. ***Note assumes all the classes in [trainPath](https://github.com/avatar42/deepstack/blob/main/config.py)\classes.txt are used so map files in [trainPath](https://github.com/avatar42/deepstack/blob/main/config.py) do not need to be remapped.***

## Train
Run **[testTorch.bat](https://github.com/avatar42/deepstack/blob/main/testTorch.bat)** to confirm setup is ready

You are now ready to run training. Locally you can use a script like **[runTrain.bat](https://github.com/avatar42/RMRR.model/blob/main/runTrain.bat)**

For other training options see [DeepStack training](https://securitycam101.rmrr42.com/2021/12/deepstack-training.html)

## Test
Once done it is a good idea to run [trainTest.py](https://github.com/avatar42/deepstack/blob/main/trainTest.py) to see how well the model works. You can use the pics and mapping files in the **debugPath** folder to quickly add found objects you missed and adjust mappings for objects in training images that were not found in testing. 

For the not found objects look for the files names [training image name].expected.jpg. ***Note zooming in when viewing the file with [labelImg](https://github.com/tzutalin/labelImg) can help with adjusting the maps***

Since "extra" objects might be dups, all found object images are saved along with and updated mapping file to the **[debugPath](https://github.com/avatar42/deepstack/blob/main/config.py)**

## Clean up
Object missed can be easily added by copying the mapping file from **[debugPath](https://github.com/avatar42/deepstack/blob/main/config.py)**

Classes not performing well can be removed with 
**python [rmClasses.py](https://github.com/avatar42/deepstack/blob/main/rmClasses.py)** ***Note this backup to [labeled](https://github.com/avatar42/deepstack/blob/main/config.py)***