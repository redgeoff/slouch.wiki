Install Slouch:

```
$ npm install couch-slouch
```

Create an instance:

```js
var slouch = require('couch-slouch')('http://localhost:5984');
```

Create a database:

```js
slouch.db.create('mydb').then(function () {
  // Database was created
});
```

Create a doc:

```js
slouch.doc.create('mydb', { foo: 'bar' }).then(function (doc) {
  // Doc was created
});
```

