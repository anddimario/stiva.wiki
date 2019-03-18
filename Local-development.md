### Run be on localhost
```
npm i
cp sites.example.js sites.js
node script/initSite
npm run dev
```

### Run fe on localhost
```
cd staticSites/basic
npm i
npm run dev
```

### Build fe
This command build in `dist/`
```
cd client
npm run build
```

### Use S3 and SES in localhost
- install https://github.com/localstack/localstack/
- install aws cli
- start localstack with S3 and SES services
- create a bucket with same name of bucket in site config, for example: aws s3 --endpoint=http://localhost:4572 mb s3://testLocalhost

### Tests
**Before**: create a site with an admin (admin@example.com with password: `password`)
```
export AWS_REGION=localhost
export DB_PREFIX='localhost_'
export SITE='localhost'
export DYNAMO_OPTIONS='{"endpoint":"http://localhost:8000"}'
export SITE_HEADER=X-SLSMU-SITE
sls dynamodb start &
npm run test
```