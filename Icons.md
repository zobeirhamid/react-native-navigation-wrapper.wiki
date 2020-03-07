# Icons

This section of the docs explains how to integrate react-native-vector-icons with this package.

## Requirements

Installing react-native-vector-icons.

## Usage

### Adding Icons:

```js
NavigationWrapper.addIcon('<icon-name>', {
  provider: Ionicons,
  name: '<icon-name-on-react-native-vector-icons>',
  size: 20,
  color: 'white',
});
```

### Get the Image Source of an Icon:

```js
const iconURL = NavigationWrapper.getIconImageSource('<icon-name>');
```

### Get the Component of an Icon:

```js
const IconComponent = NavigationWrapper.getIconComponent('<icon-name>');
```

### Get the Instance of an Icon:

```js
const iconInstance = NavigationWrapper.getIcon('<icon-name>');
```

The Instance of an Icon has mulitple use cases, it has the methods: <i>fetchImageSource()</i>, <i>setImageSource(image)</i>, <i>getImageSource()<i>, and <i>getComponent()<i>.
