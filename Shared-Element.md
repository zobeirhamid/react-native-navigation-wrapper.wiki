# Shared Element

This package supports Shared Element transitions. For react-native-navigation it uses the the build-in function. For react-navigation it uses react-native-magic-move.

## Usage

First, you need to wrap the Component which should be shared with the SharedElement component. Additionaly, you will have to set the transition prop.

```js
<NavigationWrapper.SharedElement transition={'transition-name'}>
  <Component />
</NavigationWrapper.SharedElement>
```

Then when you push a screen, you will have to use pushWithSharedElement instead of just push. Furthermore, it requires the transition property to be set.

```js
NavigationWrapper.pushWithSharedElement({
  name: 'ScreenName',
  transition: 'transition-name',
  props: {},
  options: {},
  title: 'Title',
});
```
