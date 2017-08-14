# Redu
Simple application-level state management for React apps.


## What is it?

As far as state management solutions go, Redux is already simple.  At least, that's the idea.  The reality is that while 
action creators, actions, and reducers are simple, open-ended concepts, their implementations can become unwieldy, and 
often leaves us with a lot of boilerplate.

What _is_ simple, is React's built-in **component-level** state management, where events trigger action functions, which 
in turn call `setState`, to update that component's state:
```jsx harmony
class Counter extends React.Component {
  constructor(props) {
      super(props);
      this.state = { value: 0 }; // initial state
      this.increment = this.increment.bind(this);
  }
  
  increment() { // action function, which calls this.setState
    this.setState(prevState => ({
        value: prevState.value + 1 // hooray, the state is updated!
    }));       
  }
  
  render() {
    return (
      <div>
        {this.state.value}
        <button onClick={this.increment}>+</button>
      </div>
    )
  }
}
```

No reducers, no string constants, just _event_ => _action function_ => _setState_.

Redu performs this exact same flow, but at an **application level**, where a single `StoreComponent's` state acts as 
your application-level state, and any of its descendant `SubscriberComponents` may derive props from this state, which 
can include action functions to request application-level state changes.

In short, Redu brings React's component-level state management up to the application level.

---
Next: [How does it work?](https://github.com/shaunpersad/redu/wiki/How-does-it-work%3F)