# Bootstrap

Before starting your application you can add promises which will be resolved first before starting the application.

```js
NavigationWrapper.addBootstrap(new Promise());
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
