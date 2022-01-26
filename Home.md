# DeepStack utils.

Note I have moved the training data and sample model to [its own repo](https://github.com/avatar42/RMRR.model) to keep this one from becoming too large as I expand the model.

# [DeepStack and Utils Setup](https://github.com/avatar42/deepstack/wiki/Setup)

# Utils
## [fullTest](https://github.com/avatar42/deepstack/wiki/Full-Test)
A quick Python 2.7 test to make sure your setup is working. Including the 4 custom models in the [DeepStack documentation](https://docs.deepstack.cc/custom-models-samples/index.html). ***Note their online documentation has a lot of errors in it.***
## [startDeepStack.sh](https://github.com/avatar42/deepstack/blob/main/startDeepStack.sh)
Shell script for starting DeepStack with params needed for running tests.
## [updateDeepStack.sh](https://github.com/avatar42/deepstack/blob/main/updateDeepStack.sh)
Shell script for updating then starting DeepStack with params needed for running tests. 
## [testTorch.bat](https://github.com/avatar42/deepstack/blob/main/testTorch.bat) and [testTorch.py](https://github.com/avatar42/deepstack/blob/main/testTorch.py)
Test that Torch setup is working and using your GPU ready to train.
## [localColab.bat](https://github.com/avatar42/deepstack/blob/main/localColab.bat)
Bat file to bring up my Jupyter Notebook for training with local GPU.
## [Quick Label](https://github.com/avatar42/deepstack/wiki/Quick-Label)
Runs pics in [**newPicPath**](https://github.com/avatar42/deepstack/blob/main/config.py) against all the installed object detect models to generate tag files similar to what the [**labelImg**](https://github.com/tzutalin/labelImg) would produce along with a list of all found objects (classes.txt).
## [Convert and Merge example](https://github.com/avatar42/deepstack/wiki/ConvertAndMerge)
Example of the thought process in selecting images from your cameras and merging with datasets from the web.
## [chkClasses.py](https://github.com/avatar42/deepstack/blob/main/chkClasses.py)
Program for merging the output of quickLabel (after being verified) with the data in [**trainPath**](https://github.com/avatar42/deepstack/blob/main/config.py)
## [rmClasses.py](https://github.com/avatar42/deepstack/blob/main/rmClasses.py)
Program for removing poor performing or conflicting classes from the data in [**trainPath**](https://github.com/avatar42/deepstack/blob/main/config.py)
## [trainTest.py](https://github.com/avatar42/deepstack/blob/main/trainTest.py)
Runs all the training images against the model to see where weakness are to help in adjusting image maps and or removing classes and or images that reduce accuracy.