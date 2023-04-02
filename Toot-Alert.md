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

## Setup toot
[toot login --instance botsin.space (change to your host)](https://toot.bezdomni.net/advanced.html)

## Example file
[tootAlert.bat](https://github.com/avatar42/deepstack/blob/main/tootAlert.bat)