# Pulls the most recent flagged image in the alerts folder and posts a labeled image to your Mastodon account

## Required files from this project
* [tootImg.py](https://github.com/avatar42/deepstack/blob/main/tootImg.py)
* [common.py](https://github.com/avatar42/deepstack/blob/main/common.py)
* [config.py](https://github.com/avatar42/deepstack/blob/main/config.py)

## Required packages
* Install python 
* python.exe -m pip install --upgrade pip
* pip install Image
* pip install datetime
* pip install requests
* pip install [toot](https://github.com/ihabunek/toot)

## Config
* [Edit Alert path in tootAlert.bat if needed](https://github.com/avatar42/deepstack/blob/main/tootAlert.bat)
* Create classes.txt file with the classes (seen critters) you want to toot pics of. **Note one name per line.**

## Setup toot
[toot login --instance botsin.space (change to your host)](https://toot.bezdomni.net/advanced.html)

## Example file
[tootAlert.bat](https://github.com/avatar42/deepstack/blob/main/tootAlert.bat)