# Buttons

This section of the docs describes how to utilize Buttons in the Header bar.

## Usage

The Header Navigation is divided into two parts, which allows to set buttons either on the left or right side.
You can set a ButtonBar through the navigationOptions under the header property, like the following way:

```js
const navigationOptions = {
  header: {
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
}
```

This seems rather complicated, so let's divide into smaller parts to understand it better.

First, leftButtons or rightButtons accept a Component, and the Component needs to include <NavigationWrapper.ButtonBar />, then every Button is a <NavigationWrapper.Button />.

The <NavigationWrapper.Button /> accepts five properties: title, color, icon, onPress, and onPressChange. The onPress function needs to be a function and not a arrow-function. The onPressChange allows the buttons to have an internal state which can be used to change the previous properties.
