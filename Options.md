# Options

These are the available options to customize the navigation.

```js
const navigationOptions = {
  header: {
    drawBehind: false,
    visible: true,
    backgroundColor: 'white',
    title: '',
    leftButtons: () => (
        <NavigationWrapper.ButtonBar>
          <NavigationWrapper.Button
            title="Title"
            color="blue"
            icon={NavigationWrapper.getIcon('rocket')}
            // Very important to use the function notation here.
            onPress={function() {
              this.setState({status: 'YEEEA'});
            }}
            onPressChange={{
              title: 'New Title',
              color='red',
              icon: NavigationWrapper.getIcon('heart'),
              // Very important to use the function notation here.
              onPress() {
                this.setState({status: 'NOO'});
              },
            }}
          />
        </NavigationWrapper.ButtonBar>
      ),
    // Same as leftButtons
    rightButtons: null
  },
  statusBar: {
    drawBehind: false,
    backgroundColor: 'white',
  },
  tabBar: {
    backgroundColor: 'white',
    hideLabels: false,
    visible: true,
    drawBehind: false
  }
}
```
