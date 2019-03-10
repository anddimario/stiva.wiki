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