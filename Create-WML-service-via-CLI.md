Follow the steps below to create an instance of Cloud Object Storage using the Watson Machine Learning (WML) CLI.

***Step 1:*** [Setup your IBM Cloud developer tools](Setup-your-IBM-Cloud-developer-tools)

***Step 2:*** List your IBM Cloud services using `cf services`, then find the name of your WML service instance.

***Step 3:*** Create credentials for your WML instance: `cf create-service-key "your_wml_instance" name_for_credentials -c '{"role":"admin"}'`

***Step 4:*** View the new credentials: `cf service-key "your_wml_instance" credentials_name_from_above`

***Step 5:*** Paste your credentials into [wml_credentials.json](../blob/master/settings/wml_credentials.json)
