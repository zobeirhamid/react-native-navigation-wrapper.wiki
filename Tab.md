# Tab Navigation

## Description

## Usage

You create a new Tabs Component, which will have the structure of your TabBar. You can set Tab Props either on the TabBar Component or directly on the Tab. Currently, the Tab Bar only allows pre-registered icons using react-native-vector-icons. After you created the Tabs Component you start the application.

```js
const Tabs = () => (
  <NavigationWrapper.TabBar
    // Tab Bar Props
    backgroundColor="white"
    visible
    hideLabels
    drawBehind
    // Tab Props
    labelColor="rgba(0, 0, 0, 0.6)"
    activeLabelColor="black"
    iconColor="rgba(0, 0, 0, 0.6)"
    activeIconColor="black">
    <NavigationWrapper.Tab
      route="FeedScreen"
      icon={NavigationWrapper.getIcon('home')}
      label="Label"
      labelColor="rgba(0, 0, 0, 0.6)"
      activeLabelColor="black"
      iconColor="rgba(0, 0, 0, 0.6)"
      activeIconColor="black"
    />
    <NavigationWrapper.Tab
      route="MapScreen"
      icon={NavigationWrapper.getIcon('map')}
    />
    <NavigationWrapper.Tab
      route="HotDealScreen"
      icon={NavigationWrapper.getIcon('flame')}
    />
    <NavigationWrapper.Tab
      route="FavoriteVenueScreen"
      icon={NavigationWrapper.getIcon('heart')}
    />
  </NavigationWrapper.TabBar>
);
NavigationWrapper.startTabBarApplication('AppName', Tabs);
```
