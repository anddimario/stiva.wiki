- create a file like `myModule.js` on project root, based on this template:
```
'use strict';
const sites = require('./sites');
const authorize = require('./libs/authorize');

module.exports.post = async (event, context) => {
  try {
    const siteConfig = sites[event.headers[process.env.SITE_HEADER]];
    const body = JSON.parse(event.body);

    const authorized = await authorize(event);
    if (!authorized.auth) {
      throw 'Not authorized';
    }

    const response = {
      statusCode: 200,
    };

    switch (body.type) {
      case '..':
        ...
        ...
      default:
        throw 'Undefined method'
    }

    return response;

  } catch (e) {
    console.log(e)
    const response = {
      statusCode: 500,
      body: JSON.stringify({
        message: e.toString()
      }),
    };

    return response;

  }
};

module.exports.get = async (event, context) => {
  try {
    const siteConfig = sites[event.headers[process.env.SITE_HEADER]];
    const authorized = await authorize(event);
    if (!authorized.auth) {
      throw 'Not authorized';
    }

    const response = {
      statusCode: 200,
    };

    switch (event.queryStringParameters.type) {
      case '...':
        ...
      default:
        throw 'Undefined method'
    }
    return response;

  } catch (e) {
    console.log(e)
    const response = {
      statusCode: 500,
      body: JSON.stringify({
        message: e.toString()
      }),
    };

    return response;

  }
};
```
- in `serverless.yaml` under functions's section add:
```
....
  myModuleGet:
    handler: myModule.get
    events:
      - http:
          path: /my_module
          method: get
  myModulePost:
    handler: my_module.post
    events:
      - http:
          path: /my_module
          method: post
....
```