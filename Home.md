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


## How does it work?

Redu is comprised of two functions: `createStore(Component)`, and `createSubscriber(Component, toProps)`.

Both functions take in a `React.Component`, and create and return wrapper components around them.

`createStore(Component)` creates and returns a `StoreComponent`. `StoreComponents` wrap your top-level component and manages 
the application-level state.

`createSubscriber(Component, toProps)` creates and returns a `SubscriberComponent`. `SubscriberComponents` can derive props directly out of 
the `StoreComponent's` state, props, and action functions via the `toProps` function, and pass them down to the components that they wrap.

With just these two concepts, you can keep your application state in a single `StoreComponent`, and any descendant components
can "cut the line" to receive exactly what they need from that `StoreComponent`.

`StoreComponents` and `SubscriberComponents` are just regular `React.Components` themselves, so you get all the familiarity, 
freedom, and tooling that "vanilla" React provides, but with the powerful benefits of application-level state management.

---
Next: [What problems does Redu solve?](https://github.com/shaunpersad/redu/wiki/What-problems-does-Redu-solve%3F)