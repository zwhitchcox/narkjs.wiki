# Login

#### How do I set up gmail to email new users?

edit the `config.js` file with your credentials


#### How do I check if a user is logged in on the client side?

use the abstract state, 'cl' (for 'client logged in'), which will redirect to the log in page if the user is not logged in

```js
$state('cl.mypage', {
  url: '/myurl',
  templateUrl:'mytemplate.html',
  controller: 'MyCtrl',
  controllerAs: 'mine'
})
```

#### How do I check if a user is logged in on the server side?

use the ```nark.auth.isAuth``` function to check if the user is logged in before serving the content

```js
nark.router.get('/api/logs', nark.auth.isAuth(), function* logs() {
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
```