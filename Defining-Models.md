## Table name

To get started, let's define a basic Model using the static method `extend`, and set the `$table` name property
```js
var Model = require('vitamin/model')

var User = Model.extend({

  $table: 'users'

})
```

## Primary key

Vitamin assumes that each table has a primary key column named `id`. You may define a `$pk` property to override this convention.

In addition, it assumes that the primary key is an incrementing integer value. If you wish to use a non-incrementing primary key you must set to `false` the `$incrementing` property.

```js
var User = Model.extend({

  $pk: 'uuid',

  $table: 'users',

  $incrementing: false

})
```

## Defaults

You may want to init your model's data with defaults, just use `$defaults` property as an object or function
```js
$defaults: {
  status: "Draft",
  published: false
}

// or

$defaults: function () {
  return {
    status: "Draft",
    published: false
  }
}
```

## Mass assignment

Vitamin protect against mass-assignment vulnerability which occurs when a user passes an unexpected HTTP parameter through a request, and that parameter changes a column in your database you did not expect. For example, a malicious user might send an `is_admin` parameter through an HTTP request, which is then mapped onto your model's `create` method, allowing the user to escalate themselves to an administrator.

So, to define the list of mass assignable attributes, you should use the `$fillable` property.
```js
var User = Model.extend({

  // to block all attributes, by default
  $fillable: false

  // to whitelist all attributes
  $fillable: true

  // accept only those fields
  $fillable: [ 'name', 'email', 'password' ]

})
```

## Hidden attributes

Sometimes, you wish to limit some attributes, such as passwords, from serialization. To do so, add a `$hidden` property to your model
```js
var User = Model.extend({

  // an array of hidden attributes
  $hidden: [ 'password' ]

})
```
