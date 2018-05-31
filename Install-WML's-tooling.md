### Install WML Python library and plugin for the IBM Cloud CLI
The WML Python library and plugin lets you submit training runs and experiments, deploy models plus view information about any jobs that you have in process.

***Step 1:*** Install the WML library: `pip install watson-machine-learning-client`

***Step 2:*** Download and install the WML plugin: `bx plugin install machine-learning`

### Mac procedure for exporting WML credentials _(Windows below)_
***Step 3:*** Create a file called `wml_setup.sh`.

***Step 4:*** Copy your credentials into the file as here: 
```
#!/bin/bash
export ML_INSTANCE=xxxxxxxxx
export ML_USERNAME=xxxxxxxx
export ML_PASSWORD=xxxxxxxx
```
***Step 5:*** Execute your shell file: `source wml_setup.sh`

***Step 6:*** Test that your WML plugin is properly setup: `bx ml list training-runs`

And you should see something like this: 
```
Fetching the list of training runs ...
0 records found.
OK
List all training-runs successful
```
### Windows procedure for exporting WML credentials
***Step 3:*** Create a file called `wml_setup.bat`.

***Step 4:*** Copy your credentials into the file as here: 
```
@ECHO OFF
SET ML_INSTANCE=xxxxxxxxx
SET ML_USERNAME=xxxxxxxx
SET ML_PASSWORD=xxxxxxxx
```
***Step 5:*** Execute your shell file: `wml_setup.bat`

***Step 6:*** Test that your WML plugin is properly setup: `bx ml list training-runs`

And you should see something like this: 
```
Fetching the list of training runs ...
0 records found.
OK
List all training-runs successful
```