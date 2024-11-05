I usually start by writing code directly in the main app screen for easy access. Once done, I transfer it to the component file. (Sally)

1. Create a new file `component-name.js` and store it under `components` folder.
1. A template for the component below:

``` javascript
import React from 'react';
// import libraries used in this component

/*
It's best to write a description of the component here.
For example:
parameter1 ... this is required.
parameter2 ... this is optional. default is set to 000.
*/

const ComponentName = ({parameter1, parameter2...}) => {

return (
// code for component here

/* 
Include only what you need.
For example, you do not include <View> or <SafeAreaView> unless it comes with its style like button.
*/

);
};

// Styles
const styles = StyleSheet.create({
// style for this component
});

// Set default value for optional parameters
ComponentName.defaultProps = {
  parameter2: 000,
};

// Export
export default ComponentName;
```