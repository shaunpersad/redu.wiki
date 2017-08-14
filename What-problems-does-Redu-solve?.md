### Problem #1: threading props down multiple levels

Let's say my app looks like this:
```jsx harmony
<PageComponent>
    <ChildComponent>
        <GrandChildComponent />
    </ChildComponent>
</PageComponent>
```
If the `GrandChildComponent` wanted to utilize props or state from the `PageComponent`, you'd have to pass them down
first to the `ChildComponent`, then to the `GrandChildComponent`. Also, if you wanted to modify the `PageComponent`'s
state from the `GrandChildComponent`, you'd have to pass down an action function in the same manner, so that the 
`GrandChildComponent` would be able to call it.

With Redu, the application-level state is stored in the `StoreComponent` which wraps the `PageComponent`, and the 
`GrandChildComponent` gets wrapped in a `SubscriberComponent`, which can pass down anything to the `GrandChildComponent` 
that it needs from the `StoreComponent` as props:
```jsx harmony
<StoreComponent>
    <PageComponent>
        <ChildComponent>
            <SubscriberComponent>
                <GrandChildComponent />
            </SubscriberComponent>
        </ChildComponent>
    </PageComponent>
</StoreComponent>
```


### Problem #2: Scattered application state

Redu can eliminate as much component-level state as you want, and combine them into a single application-level state
object. Your descendant components can then pull out or modify whichever properties of this state that they wish. 

Condensing your application's state into a single object can be beneficial for quickly understanding what an app
does and how it does it, along with other bonuses like being able to serialize/store/deserialize your app state.
 
That said, there's nothing wrong with having component-level state. You have the freedom to choose what state should be
application-level and what should be component-level.


### Problem #3: Redux boilerplate

It's no secret that implementing a new stateful feature in Redux can be a chore. You create action creators, actions, 
and reducers, and if what you need to do is asynchronous, there are even more hoops to jump through.

With Redu, the process is almost exactly the same as creating a stateful feature in a single "vanilla" component, with 
the addition of implementing simple `toProps` functions to allow ancestor components to derive what they need out of the
store as props.

---
Next: [Usage](https://github.com/shaunpersad/redu/wiki/Usage)