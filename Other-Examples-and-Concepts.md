All examples are available under the [`examples/`](https://github.com/shaunpersad/redu/tree/master/examples) directory. To run them, simply open up the `index.html` file from the respective `dist/` directory of the example you wish to run. The actual source components and stores are under the `src/` directories.


### Basic example
The basic example from the  previous section can be found in the [`basic`](https://github.com/shaunpersad/redu/tree/master/examples/basic) directory.

Begin tracing in the [`basic/src`](https://github.com/shaunpersad/redu/tree/master/examples/basic/src) directory from [`app.js`](https://github.com/shaunpersad/redu/blob/master/examples/basic/src/app.js) => [`stores/ColorListStore.js`](https://github.com/shaunpersad/redu/blob/master/examples/basic/src/stores/ColorListStore.js) => [`components/ColorList.jsx`](https://github.com/shaunpersad/redu/blob/master/examples/basic/src/components/ColorList.jsx), etc.


### Real-world example
In the [`github-users`](https://github.com/shaunpersad/redu/tree/master/examples/github-users) directory, you will find a fully commented real-world example application. The app searches for Github users and allows you to display them.

Begin tracing in the [`github-users/src`](https://github.com/shaunpersad/redu/tree/master/examples/github-users/src) directory from [`app.js`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/app.js) => [`stores/PageStore.js`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/stores/PageStore.js) => [`components/Page.jsx`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/components/Page.jsx), etc.

Important things to note from this example:
- By viewing the `PageStore.js` file, you should be able to determine almost exactly what this app does and how it does it by inspecting the singular `initialState` object, the defined actions that you can perform to modify the state, and the supplied props.
- In `app.js` we're mounting the `PageStore` component, not the `Page` component, because `PageStore` wraps `Page` to become the new top-level component.
- Not every child component needed to be a `SubscriberComponent`, only the ones that needed to derive their props out of the `PageStore` `StoreComponent`.
- As a result of removing state from the components, most of the child components could be represented as functional components, rather than class-based.


### SubStores
Applications do not necessarily need to rely on a single top-level store. There may be other stores below the top-level store. These types of stores are called "substores" because 1) they are "below" (_sub_) some other store, and 2) they are usually _sub_scribed to the store above them.

There are two main use cases for implementing a substore:

#### 1. A "mini-app" within a bigger app
This is when there is a section of your app whose state and relevant action functions are relatively isolated from the rest of the application.

The advantages of implementing a substore here is: 
1. Acting as a "stop-gap" for rendering, since any state changes triggered by the substore' child components will not propagate up to the entire app to the top-level store, but will stop at the substore. This results in better performance for larger application.
2. Better organization of the state, props, and action functions of very large applications.

An example of this type of substore can be found in the [`github-users-substore`](https://github.com/shaunpersad/redu/tree/master/examples/github-users-substore) directory. This example is derived from the [`github-users`](https://github.com/shaunpersad/redu/tree/master/examples/github-users) example, with the addition of now being able to search through the selected user's repos. In this example,
the user section is broken out into its own substore.

#### 2. A "higher-level" state that can keep track of or modify the app's state
A concrete example of what this means is implementing an "undo" button for the entirety of your app. In this scenario, you'd need to keep track of all of your app's state changes, and when the undo button is clicked, revert back to a previous state. This scenario treats the "regular" store as the substore, and implements a store above that one to manage the history.

An example of this type of substore can be found in the [`basic-substore`](https://github.com/shaunpersad/redu/tree/master/examples/basic-substore) directory. In this example,
the color picker from our [`basic`](https://github.com/shaunpersad/redu/tree/master/examples/basic) example now implements an undo button, which reverts back to the previously selected color.