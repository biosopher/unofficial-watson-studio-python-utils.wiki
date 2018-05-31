***Endpoints***
The examples below use Cloud Object Storage’s US South endpoint.  When connecting to a COS instance in `eu-gb`, then use https://s3.eu-geo.objectstorage.service.networklayer.com. 

***List all buckets***
`aws --endpoint-url https://s3-api.us-geo.objectstorage.softlayer.net s3 ls`

***List bucket contents***
`aws --endpoint-url=https://s3-api.us-geo.objectstorage.softlayer.net s3 ls s3://{bucket_name}`

***Delete bucket***
`aws --endpoint-url=https://s3-api.us-geo.objectstorage.softlayer.net s3 rb s3://{bucket_name} --force`

***Delete all objects in a specified bucket recursively***
`aws --endpoint-url=https://s3-api.us-geo.objectstorage.softlayer.net s3 rm --recursive s3://{bucket_name}`
