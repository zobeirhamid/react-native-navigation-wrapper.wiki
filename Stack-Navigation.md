# Stack Navigation

## Description

Currently, there is not really a Stack flow, since you can reach from one screen any other screen. This will most likely be changed in the future, so there a legitimate navigation flows with authorization.

## Usage

First, you will need to register every screen you want to add to your navigation.
Second, you start the application.

```js
NavigationWrapper.registerScreen({
  name: 'ScreenName',
  Component: ScreenComponent,
  options: {},
});

NavigationWrapper.startStackApplication('AppName', 'ScreenName');
```
