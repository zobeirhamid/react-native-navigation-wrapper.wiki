# Bootstrap

## Adding Promise

Before starting your application you can add promises which will be resolved first before starting the application.

```js
NavigationWrapper.addBootstrap(RealmService.open(databaseOptions, sync));
```

## Starting Application

### Tab Navigation

```js
NavigationWrapper.startTabBarApplication('ReactNativeNavigationWrapper', Tabs);
```

### Stack Navigation

```js
NavigationWrapper.startStackApplication('Hungri', 'FeedScreen');
```
