I usually start by writing code directly in the main app screen for easy access. Once done, I transfer it to the component file. (Sally)

1. 1. Create a new file `component-name.js` and store it under `components` folder.
1. 2. A template for the component below:

``` javascript
import React from 'react';
// import libraries used in this component

const ComponentName = ({parameter1, parameter2...}) => {

return (
// Include only what you need
/* 
For example, you do not include <View> or <SafeAreaView>
It is only used once in a page.
*/
);
};

// Export
export default ComponentName;
```