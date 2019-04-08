1. Create the file `sites.js` in root
2. Past in the file
```
module.exports = {
  localhost: {
    fromAddress: 'noreply@example.com', // email address in from for ses emails
    frontendUrl: 'http://localhost/', // based frontend url, used for example in email templates
    bucketName: 'testLocalhost', // bucket name used for uploads
    dbPrefix: 'localhost_', // use a prefix to have different tables based on site
    tokenSecret: 'testlocalhost', // jwt token secret
    users: { // extra fields allowed for user informations
      fields: ['fullname']
    },
    uploadsPermissions: {
      creators: ['user', 'admin'], // allowed creators
      viewers: ['user', 'admin'], // allowed viewers
    },
    contents: { // contents informations
      post: { // content type
        table: 'contents', // table name in dynamo
        fields: ['contentText', 'title'], // extra fields allowed to get in body for extra informations
        creators: ['user', 'admin'], // allowed creators
        editors: ['admin'], // allowed editors
        viewers: ['guest', 'admin'], // allowed viewers
        allowFilters: ['<', '>'], // allowed filters in contents list
        projection: ', title, contentText' // projection fields for contents list
      }
    },
    transaction: true, // if it's true, enable transaction endpoint for contents
    availableTransaction: { // allowed transactions
      // 'table': {condition: '..', update: ''}
      'contents': { condition: 'title = :title', update: 'SET contentText = :contentText' }
    },
    registration: true, // if it's true, enable registration
    passwordRecovery: true, // if it's true, enable password recovery
    emailTemplates: { // email templates mapping 
      passwordRecovery: 'examplePasswordRecovery'
    },
    emailSubjects: { // email subjects mapping
      passwordRecovery: 'Recovery your password'
    },
    validators: { // validators used for request validation
      'login': {
        properties: {
          email: { format: 'email' }
        },
        required: ['email']
      },
      'recoveryToken': {
        properties: {
          email: { format: 'email' }
        },
        required: ['email']
      },
      'passwordRecovery': {
        properties: {
          token: { type: 'string' },
          password: { type: 'string' }
        },
        required: ['token', 'password']
      },
      'registration': {
        properties: {
          email: { format: 'email' },
          password: { type: 'string' }
        },
        required: ['email']
      },
      'content-add': {
        post: {
          properties: {
            contentText: { type: 'string' },
            title: { type: 'string' }
          }
        }
      },
      'content-update': {
        post: {
          properties: {
            contentText: { type: 'string' },
            title: { type: 'string' }
          }
        }
      }
    }
  }
};
```
3. Create the site: `node scripts/initSite`
4. (Optional) Create an user: `node scripts/createUser`

## Contents
You can add contents in different table. `viewers` is an array of roles that specified the roles that can read the content, if `guest` role is specified, this allow not authenticated users. 
`creators` if an array of roles that can write the content. `editors` is used to define which group can edit the contents, if the group is not defined, only creator can edit it.
In the example above it's defined a post content that use the table `contents` in dynamodb. It allow in the request the extra fields: 'contentText', 'title'. Only some group can edit the contents, but all can see them.

### List filters and projection
- `allowFilters`: if true, you can pass in request params a `filters_expression` and a `filters_values` based on [dynamodb filters](https://docs.aws.amazon.com/en_us/amazondynamodb/latest/developerguide/Expressions.OperatorsAndFunctions.html), an example:
```
curl -H "Authorization: Bearer MY_TOKEN" -H "X-SLSMU-SITE: localhost" "http://localhost:3000/contents?type=list&contentType=post&filters=title%20%3D%20test"
```
**NOTE** You must encode your filter using encodeURIComponent
- `projection`: by default only id, createdAt and creator are returned from contents list, you can add here a list of fields that must be returned

## Validation
Validations use [ajv](https://github.com/epoberezkin/ajv), you can add validators on sites.js, then add in your code: 
```
...
validation(ref, data)
...
```
Where ref is the object key and data is body or params.
For each contents, in definitions there's a `fields` value, an array with the fields in body that must insert in dynamo.
For example, above there's the validation for registration, login and contents POST api

## Share a table
You can add multiple contents in one table and use filters to get the right content based on a type.

## Email templates and subjects
The email function use for each site in config the objects:
- `emailTemplates`: a mapping from a reference (object key) and the template name in the directory (object value)
- `emailSubjects`: a mapping from a reference (object key) and a text used for the email subject (object value)

### Transaction
Transaction endpoint `/contents` use DynamoDB write transactions. You must activate it on site's configuration (`transaction: true`) and then define transaction rules, in `availableTransaction`, for example:
```
  availableTransaction: {
    // 'table': {condition: '..', update: ''}
    'contents': { condition: 'title = :title', update: 'SET contentText = :contentText' }
  },
```
`availableTransaction` is an object that use `condition` and `update` to limit the api usage. The payload in POST request is something like:
```
{
  "type": "transaction",
  "items": {
    "contents": {
      "id": {"S":"128300c0-7340-4286-a72c-44dd770642b3"},
      "values": {":title":{"S":"nuovo formd"},":contentText":{"S":"aggiornato"}}
    }
  }
}
```