# Routing

#### How do I route REST API requests?

use ```nark.router```

```js
nark.router.get('/api/logs', function* logs() {
  this.body = [{
      id:1,
      description: 'Started Job Process!',
      date: new Date() - 60000 * 50
    }, {
      id:2,
      description: 'Completed Job Process!',
      date: new Date()
  }]
})