# Navigator

This section of the docs is about how to navigate through your application.

## Regular

### Push

```js
NavigationWrapper.push({
  name: 'ScreenName',
  props: {},
  options: {},
  title: 'Title',
});
```

```js
NavigationWrapper.pop();
```

## Modal

```js
NavigationWrapper.showModal({
  name: 'ScreenName',
  props: {},
  options: {},
  title: 'Title',
});
```

```js
NavigationWrapper.dismissModal();
```
