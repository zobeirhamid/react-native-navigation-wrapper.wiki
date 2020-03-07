# Installing

## Requirements

You either need react-navigation or react-native-navigation installed to use the package.

## npm

`npm install --save react-native-navigation-wrapper`

## Usage

First, you need to import the main package:

```js
import NavigationWrapper from 'react-native-navigation-wrapper';
```

Second, you import the configuration you wanna use:

```js
import ReactNavigation from 'react-native-navigation-wrapper/ReactNavigation';
```

```js
import ReactNativeNavigation from 'react-native-navigation-wrapper/ReactNativeNavigation';
```

```js
import HybridNavigation from 'react-native-navigation-wrapper/HybridNavigation';
```

After that you set the configuration you wanna use:

```js
NavigationWrapper.setNavigation(ReactNativeNavigation);
```

All together:

```js
import NavigationWrapper from 'react-native-navigation-wrapper';
import ReactNativeNavigation from 'react-native-navigation-wrapper/ReactNativeNavigation';
NavigationWrapper.setNavigation(ReactNativeNavigation);
```

This code should be at the beginning of your index file.
