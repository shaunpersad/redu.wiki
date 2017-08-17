All examples are available under the [`examples/`](https://github.com/shaunpersad/redu/tree/master/examples) directory. To run them, simply open up the `index.html` file from the respective `dist/` directory of the example you wish to run. The actual source components and stores are under the `src/` directories.


### Basic example
The basic example from the  previous section can be found in [`readme-redu/`](https://github.com/shaunpersad/redu/tree/master/examples/readme-redu)

Begin tracing in the [`readme-redu/src`](https://github.com/shaunpersad/redu/tree/master/examples/readme-redu/src) directory from [`app.js`](https://github.com/shaunpersad/redu/blob/master/examples/readme-redu/src/app.js) => [`stores/ColorListStore.js`](https://github.com/shaunpersad/redu/blob/master/examples/readme-redu/src/stores/ColorListStore.js) => [`components/ColorList.jsx`](https://github.com/shaunpersad/redu/blob/master/examples/readme-redu/src/components/ColorList.jsx), etc.


### Real-world example
In the [`github-users`](https://github.com/shaunpersad/redu/tree/master/examples/github-users) directory, you will find a fully commented real-world example application. The app searches for Github users and allows you to display them.

Begin tracing in the [`github-users/src`](https://github.com/shaunpersad/redu/tree/master/examples/github-users/src) directory from [`app.js`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/app.js) => [`stores/PageStore.js`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/stores/PageStore.js) => [`components/Page.jsx`](https://github.com/shaunpersad/redu/blob/master/examples/github-users/src/components/Page.jsx), etc.

Important things to note from this example:
- By viewing the `PageStore.js` file, you should be able to determine almost exactly what this app does and how it does it by inspecting the singular `initialState` object, the defined actions that you can perform to modify the state, and the supplied props.
- In `app.js` we're mounting the `PageStore` component, not the `Page` component, because `PageStore` wraps `Page` to become the new top-level component.
- Not every child component needed to be a `SubscriberComponent`, only the ones that needed to derive their props out of the `PageStore` `StoreComponent`.


### SubStores
Applications do not necessarily need to rely on a single top-level store. There may be other stores below the top-level store. 