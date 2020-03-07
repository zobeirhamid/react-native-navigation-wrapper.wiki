# Screen

This section of the 

## Register a Screen

If you wanna include a Screen to your navigation flow, you would have to register it beforehand.

```js
NavigationWrapper.registerScreen({
  name: 'ScreenName',
  Component: ScreenComponent,
  options: {},
});
```

## Providers

Additionaliy, you also can add Providers which will be applied to all register screens.

```js
NavigationWrapper.addProvider(Provider, {});
```

Here is a Redux example

```js
import {Provider as ReduxProvider} from 'react-redux';
import {createStore} from 'redux';
const store = createStore();
NavigationWrapper.addProvider(ReduxProvider, {store});
```

## Options

You can set navigationOptions either when you register a screen or at the screen component itself as static variable.

```js
class ScreenComponent extends React.Component {
  static navigationOptions = {};
}
```
