### Rails server hangs on certain HTTP requests

This may occur with HTTP requests that contain `"Content-Type": "application/json"` in the header but have no request body (eg. GET requests). The server is [configured](https://github.com/uoft-tapp/tapp/blob/master/config/puma.rb#L7) to allow multithreading. However, when parsing more than one of these requests (on multiple threads), deadlocking causes the server to hang. This issue has been [submitted](https://github.com/rails/rails/issues/29693) by @freeatnet. 

This can be prevented by removing the `Content-Type` header field.

### React warnings

#### Navbar

~~The following warning messages (or equivalent) are expected:~~
```
Warning: validateDOMNesting(...): <a> cannot appear as a descendant of <a>. See Auth > MenuItem > SafeAnchor > a > ... > Link > a.

Warning: validateDOMNesting(...): <a> cannot appear as a descendant of <a>. See ViewTabs > NavItem > SafeAnchor > a > ... > Link > a.
```
~~This is caused by nesting React Router `Link` components inside React Bootstrap `NavItem` components (eg. <https://github.com/uoft-tapp/tapp/blob/master/app/javascript/app/components/navbar.js#L66>).~~

~~The `NavItem` component is rendered as an anchor `<a>` inside a list item `<li>`. The `Link` component is rendered inside this anchor as another anchor.~~

~~Given that this issue occurs because of the structure of library React components, it would be resolvable by rewriting the `Navbar` component without the use of React Bootstrap `NavItem` components. Otherwise, the warnings are expected and should be ignored.~~

This issue has now been resolved by rewriting the `Navbar` component without using React Bootstrap `NavItem` components.

### Navbar tab styling doesn't change when a tab is 'active'

The current [Navbar](https://github.com/uoft-tapp/tapp/blob/master/app/javascript/app/components/navbar.js#L65) component code is repetitive and could be refactored by creating a custom component that contains a `NavItem` and its contents. However, the React Bootstrap `Navbar` `activeKey` system, which appropriately styles a `NavItem` with the `active` prop, applies the `active` prop to its immediate children. If its immediate children are not `NavItem` components (eg. if they are custom React components that contain `NavItem`s), `active` will not be applied intelligently and the expected tab styling will not occur.

### [`App`](https://github.com/uoft-tapp/tapp/blob/master/app/javascript/packs/app.js#L39) uses `React.Component.forceUpdate()`

The state of the `App` component does not change when the `appState` object changes, given that we do not set its state. We pass in `appState` as a prop to the component rendered by `App`, but React does not detect changes in the `_data` container in `appState` when it is used as a prop. Thus, we use `forceUpdate()` to force React to re-render App (and the rest of the React DOM) when we detect that `appState` has changed. This may be an unideal solution if  you believe that `forceUpdate()` should only be used to override React's "normal" way of doing things.

An alternative would be to set `appState` to be part of the state of `App`, and to update it when we detect that `appState` has changed. The use of `setState()` should cause React to re-render this component and its children.

### [WIP] AppState structure

One of the overarching principles of our app front-end is statelessness: our React components render and re-render based on the props they are passed, but maintain no internal state. This makes the components simple to test and reduces their complexity. The components are all passed a copy of a central state component (in a Redux-like model) which we call appState.

appState is a container for 3 types of information:
1. Data from our app's backend (eg. the list of applicants)
2. State information associated with our view components (eg. which navbar tab is currently selected)
3. Functions for getting and setting (1) and (2)

We want to ensure that (1) is kept completely consistent with the data stored in the back-end. This means that, when we want to make a change to that data, we make the change in the back-end (using an API call), and only when we know that the change was made successfully do we update (1) correspondingly.

We also want to keep track of which changes are being made to (1) and (2), and to reduce the complexity of our component logic. Thus, we only allow components to modify (1) and (2) using (3). 
This means that we can organize (1) and (2) using whatever data structures we want, and change the data structures as necessary, without having to inform our components. For example, we may initially store our applicants in (1) in a Javascript list, but decide to transition to using a Javascript object instead. The change will be made in (1) and in any associated getters and setters in (3). Meanwhile, our components will continue using those getters and setters without knowing (or needing to know) that the change was made.

**Goal 1:** Although appState is passed as a single large object to our components, the components only use (3), and we want to ensure that they are not able to (accidentally or intentionally) modify (1) or (2) directly.

**Goal 2:** We want to take advantage of React's "intelligent"/"automagic" rendering by ensuring that components know when appState was updated, so that they can re-render as appropriate.

Thus, we want to protect appState and effectively make it opaque to our components, while still informing the components that appState has changed.
***
Initially, I chose Backbone (and the extension [Backbone Nested](https://github.com/afeld/backbone-nested)) to store (1) and (2). The primary attraction of the Backbone Model object is that, when changes to the model are made using Backbone's `get` and `set` methods, the model produces `change` events. Backbone also allows other objects/functions to subscribe to those `change` events. This seemed like a natural fit for our app: we could allow component(s) to listen to our Backbone data container model, and re-render when they heard a `change` event.

However, I made the mistake of thinking that the data returned by the model `get` function was a deep copy of the actual data stored in the model. That was not the case, and hence, many of our getter functions in (3) produce side-effects on (1) and (2) **or** return data that could be used to directly access and modify data in (1) and (2).
For example, in `getUnassignedApplicants` [as it was originally written](https://github.com/uoft-tapp/tapp/blob/master/app/javascript/app/appState.js#L714), we are deleting applicants from our applicants list in (1) unintentionally.
***
One way to remedy the situation is to wrap the Backbone model `get` and `set` methods in our own methods, which ensure that the data returned/passed in is a deep copy. I have implemented this solution in [PR #107](https://github.com/uoft-tapp/tapp/pull/107): specifically, I have used `JSON.parse(JSON.stringify(...))` to [make a deep copy of the data](https://github.com/uoft-tapp/tapp/blob/acfa0c6c4f63b69be6811e5325ea2ba02328a340/app/javascript/app/appState.js#L86) where needed. Note that there may be faster methods of deep copying Javascript data.

In this PR, I have added additional protection to (1) and (2) by storing these in a [local appState constructor variable](https://github.com/uoft-tapp/tapp/blob/acfa0c6c4f63b69be6811e5325ea2ba02328a340/app/javascript/app/appState.js#L76). Because this is a local variable, it is accessible only from within the constructor. Our wrapper `get` and `set` functions are also defined in the constructor, although they are class functions, which gives them access to that variable and its internal data. However, functions defined outside the constructor do not have that access.

However, a downside of this approach is that it is significantly (2-3 times) slower than before when modifying large amounts of data in appState (for example, when loading a list of applicants).
***
Another remedy may be to change the type of the appState container for (1) and (2) - perhaps to an [Immutable](https://facebook.github.io/immutable-js/) object? Or to an object of our own design, on which deep copying is done more quickly (consider the code [here](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/eval) under the heading *Accessing member properties*)?

Ultimately, it would be good to find a solution that does not require rewriting many of the functions in (3).

### Immutable `has*` and `get*` fail for applicants/applications/etc. that exist

Data that is fetched from the database is received and parsed as JSON object. However, when we [insert this data](https://github.com/uoft-tapp/tapp/blob/a0cca654b960ed049ead06130b18d0f1a3bd1df3/app/javascript/app/appState.js#L937) into our appState data container, we need to convert it to a (nested) Immutable object using [Immutable's `fromJS()`](http://facebook.github.io/immutable-js/docs/#/fromJS).

Unfortunately, as the documentation for `forJS` explains:
> when using JS objects to construct Immutable Maps, [...] JavaScript Object properties are always strings, even if written in a quote-less shorthand, while Immutable Maps accept keys of any type.

Thus, although the structure for much of our appState data is `{ numerical id: data }`, the numerical ids that are used as keys are stored as strings rather than as numbers. For example, our [list of courses](https://github.com/uoft-tapp/tapp/wiki/appState-internal-data-structure#db-data) is originally a JS object that has a numerical positionId keys. However, when a list of courses is converted to an Immutable object using `toJS` those positionId keys are stored as strings.

The issue occurs when, elsewhere in our application, we attempt to reference a property in appState using Immutable's `get*` with a numerical key. As per the Immutable documentation:
> Property access for JavaScript Objects first converts the key to a string, but since Immutable Map keys can be of any type the argument to get() is not altered.

This means that the numerical key does not exist in our Immutable object; we must use the equivalent string key instead.

The (hacky) workaround has been to convert numerical ids to strings in our appState functions where they are being used to access appState properties (eg. [appState.js#L647](https://github.com/uoft-tapp/tapp/blob/4d14650ea94fbed38c0afd005476f83a5f8a1b24/app/javascript/app/appState.js#L647)), and, when using these numerical ids as references elsewhere in appState, to use strings rather than numbers (eg. [appState.js#L371](https://github.com/uoft-tapp/tapp/blob/a0cca654b960ed049ead06130b18d0f1a3bd1df3/app/javascript/app/appState.js#L371)).