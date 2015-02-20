ng ui router
============
https://github.com/angular-ui/ui-router

ng-viewはmultiviewに対応していないので、ui routerを使用する。

使用例
-----

* jsからのステート遷移
```
$state.transitionTo('state')
$state.go('state', {params: 'data'})
```

* controller間の値参照
```
resolve: {
  contacts: ['contacts',
    function( contacts){
      return contacts.all();
    }]
}
```
