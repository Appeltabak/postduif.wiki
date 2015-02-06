# Installation

This guides contains more info about the development setup of Postduif.

## virtualenv
virtualenv is a nifty tool to keep your python environment isolated from the rest of python projects. That's extremely useful when you have the same library in multiple projects but with different versions.

To create a virtualenv:
```
virtualenv -p python=python3 .env
```

To activate the virtualenv:
```shell
. ./.env/bin/activate
```
To deactivate the virtualenv just type:
```shell
deactivate
```
### Requirements
To install all the required libraries and frameworks for Postduif, execute the following command:
```shell
pip install -r requirements.txt
```