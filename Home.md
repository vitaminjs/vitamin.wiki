## Introduction

Vitamin provides a simple and easy to use ActiveRecord implementation for working with your database. It supports **Postgres**, **MySQL**, **MariaDB**, **SQLite3**, and **Oracle** databases, featuring both promise based and traditional callback interfaces, providing lazy and eager relationships loading, life-cycle events, default attributes, mass assignment protection, and more.

## Installation

```
$ npm install --save vitamin
```
Then install one of the supported database drivers
```
$ npm install pg
$ npm install sqlite3
$ npm install mysql
$ npm install mysql2
$ npm install mariasql
$ npm install strong-oracle
$ npm install oracle
```

## Initialisation

The database connection is initialized by passing a config object to model's static method `connection`
```js
var Model = require('vitamin/model')

// An example of config object for MySQL which will be used by knex
Model.connection({
  client: 'mysql',
  connection: {
    host     : '127.0.0.1',
    user     : 'your_database_user',
    password : 'your_database_password',
    database : 'myapp_test',
    charset  : 'utf8'
  }
})
```
The [knex documentation](//knexjs.org/#Installation) provides other examples for different databases.

## Usage

* [Defining models](//github.com/vitaminjs/vitamin/wiki/Defining-Models)
* [CRUD Operations](//github.com/vitaminjs/vitamin/wiki/CRUD-Operations)
* [Associations](//github.com/vitaminjs/vitamin/wiki/Associations)
* [Queries](//github.com/vitaminjs/vitamin/wiki/Queries)
