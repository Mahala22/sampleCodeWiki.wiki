### React Component (Correction)

``` javascript 
import React from 'react'

class SomeListComponent extends React.Component {
  
  handleClick = (index) => {
    this.props.onClick(index)
  }

  renderElement = (item, index) => {
    return <li onClick={() => this.handleClick(index)}>{item.text}</li>
  }

  render () {
    return (
      <ul style={{ backgroundColor: 'red', height: 100 }}>
        {this.props.items.map((item, i) => this.renderElement(item, i))}
      </ul>
    )
  }
}

export default SomeListComponent 
```


### Problems
1. constructer declared but no super(props) in it therefor it will have props undeclared error.
2. handleClick and renderElement were declared but they were not binded using "this" in the constructor.
3. shouldComponentUpdate() is redundant as the component is going to be update as we change the props.
4. storing the props in the state is a bad practice there for its not recommended to store the props in the state if we are directly reading the values from the props.

### Solution(Please refer the above sample code)
1. Removed the constructor as we are directly accessing the props values and replaced "this.state" with "this.props" while reading the value of the props in some places.
2. Implemented the arrow function for the binding handleClick and renderElement.
3. Removed the shouldComponentUpdate().
4. Again Removed the constructor as we are directly accessing the props values and not declaring the state values.
