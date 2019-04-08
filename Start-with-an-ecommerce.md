### Start with an ecommerce

- Clone https://github.com/anddimario/stiva
- Install dependencies
- Add a configuration (see the [docs](https://github.com/anddimario/stiva/wiki)). In the site's configuration add (in `contents` object):
```
      products: {
        table: 'products',
        creators: ['admin'],
        fields: ['name', 'description', 'price', 'quantity'], // field to get in body
        viewers: ['guest', 'buyer', 'admin'], // allowed viewers
        allowFilters: ['<', '>', '='], // allowed filters in contents list
        projection: ', name, description, price, quantity' // projection fields for contents list
      },
      orders: {
        table: 'orders',
        creators: ['buyer', 'admin'],
        fields: ['items', 'total', 'address'], // field to get in body
        viewers: ['owner', 'admin'], // allowed viewers
        allowFilters: ['<', '>', '='], // allowed filters in contents list
        projection: ', items, total, address' // projection fields for contents list
      },
```
- (optional) Add transaction, for example:
```
    transaction: true,
    availableTransaction: {
      'products': { condition: 'quantity > :min_qty', update: 'SET quantity = :new_quantity' }
    },
```
- Run site init to create


### Extras
For frontend features, you can use https://github.com/anddimario/stiva-basic-fe as start frontend and then you can read [how create a cart in vue.js](http://voerro.com/en/tutorials/r/simple-persistent-shopping-cart-implementation-with-vuejs-2-and-vuex-in-laravel-5/2) and the [paypal smart button](https://developer.paypal.com/docs/checkout/#try-the-buttons)