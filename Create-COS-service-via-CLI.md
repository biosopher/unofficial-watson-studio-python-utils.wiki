Follow the steps below to create an instance of Cloud Object Storage using the Watson Machine Learning (WML) CLI.

***Step 1:*** [Setup your IBM Cloud developer tools](Setup-your-IBM-Cloud-developer-tools)

***Step 2:*** List your IBM Cloud resources `bx resource service-instances`, then find your COS service instance.

***Step 3:*** Create credentials for your COS instance: `bx resource service-key-create "name_for_your_credentials" Manager --instance-name "your_cos_name" --parameters '{"HMAC":true}'`

***Step 4:*** Paste your credentials into [cos_credentials.json](../blob/master/settings/cos_credentials.json)
