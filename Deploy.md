### Deploy backend
```
sls deploy --site-header X-SLSMU-SITE --dynamo-options '{}' --s3-options '{}' --ses-options '{}' --aws-region YOUR_REGION
```

### Deploy frontend
1. create a bucket
2. in your static frontend, build for create dist
```
export API_URL=https://myapigatewayendpoint
export SITE=mysitenameforheaderkey
npm run build
```
3. deploy
```
serverless client deploy --region YOUR_REGION --s3-bucket YOUR_BUCKET_NAME
```
**NOTE** Other info on: https://github.com/fernando-mc/serverless-finch