### Install WML Python library and plugin for the IBM Cloud CLI
The WML Python library and plugin lets you submit training runs and experiments, deploy models plus view information about any jobs that you have in process.

***Step 1:*** Ensure you are using Python 3.5+.  We also recommend that you use a [package and environments management tool like Conda](https://conda.io/docs/user-guide/getting-started.html).

***Step 2:*** Install the WML library: `pip install watson-machine-learning-client`

***Step 3:*** Download and install the WML plugin: `bx plugin install machine-learning`

### Mac procedure for exporting WML credentials _(Windows below)_
***Step 4 (Mac/Linux):*** Create a file called `wml_setup.sh`.

***Step 5 (Mac/Linux):*** Copy your credentials into the file as here: 
```
#!/bin/bash
export ML_ENV=https://ibm-watson-ml.mybluemix.net
export ML_INSTANCE=xxxxxxxxx
export ML_USERNAME=xxxxxxxx
export ML_PASSWORD=xxxxxxxx
```
***Step 6 (Mac/Linux):*** Execute your shell file: `source wml_setup.sh`

***Step 7 (Mac/Linux):*** Test that your WML plugin is properly setup: `bx ml list training-runs`

And you should see something like this: 
```
Fetching the list of training runs ...
0 records found.
OK
List all training-runs successful
```
### Windows procedure for exporting WML credentials
***Step 3 (Windows):*** Create a file called `wml_setup.bat`.

***Step 4 (Windows):*** Copy your credentials into the file as here: 
```
@ECHO OFF
SET ML_INSTANCE=xxxxxxxxx
SET ML_USERNAME=xxxxxxxx
SET ML_PASSWORD=xxxxxxxx
```
***Step 5 (Windows):*** Execute your shell file: `wml_setup.bat`

***Step 6 (Windows):*** Test that your WML plugin is properly setup: `bx ml list training-runs`

And you should see something like this: 
```
Fetching the list of training runs ...
0 records found.
OK
List all training-runs successful
```