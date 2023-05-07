## Super & Super(props)

**Super():** 

This is required when we need to access some variables of its parent class.

**Props:** 

Used for passing data from one component to another. Props data is read-only, which means that data coming from the parent should not be changed by child components.

**Explanation:**

If we want to use `this.props` inside the constructor we need to pass it with the `super()` function. Otherwise, we don’t want to pass props to `super()` because we see `this.props` are available inside the render function

CodeSandbox [example](https://codesandbox.io/s/super-super-props-1tintm?file=/src/MyComponent.js)

**Example:**
```js    
import React from "react";

class MyComponent extends React.Component {
    constructor(props) {
        //super(props);
        console.log(props);
        console.log(this.props);
    }

    render() {
        return <div>Hello | {this.props.title}</div>; // Defined
    }
}

export default MyComponent;
```

## How to set default props in React

```js
import React from 'react';

class CustomButton extends React.Component {
  render() {
    return (
      <button style={{color: this.props.color}}>Hello World</button>
    );
  }
}

// Setting default value for props
CustomButton.defaultProps = {
  color: 'blue'
};


export default class App extends React.Component {
  render() {
    return (
      <div>
        <CustomButton /> {/* props.color will be set to default blue */}
        <CustomButton color="green"/> {/* props.color set to green */}
      </div>
    );
  }
}
```