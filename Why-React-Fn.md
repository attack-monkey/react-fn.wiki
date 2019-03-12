React-Fn is a functional approach to React.

Which in short means:
- All components are functional - with very little logic in them.
- Components do not hold any state information.
- State instead is stored in one place as a pure javascript object.
- State can only be updated through Actions.

This causes an elegant separation of components / state / actions.

## Functional vs Object Oriented

The big difference between a Functional Program and an Object Oriented one is the treatment of state and functions.

In a functional program state and function is separate...

```javascript

const state = 0;

function increment(state) {
  return state + 1;
}

```

In the above, the function is **stateless**. It has no concept of it's own state, other than that which is passed in.

In an Object Oriented Program state (properties) and functions (methods) tend to reside on the object. Objects are usually constructed from either classes (es6+), constructor functions (the old school), and factories (Another pattern that also generates objects).

```javascript

stateAndFunction = class {
  	constructor() {
    	this.state = 0;
    }
	increment() {
    	this.state++;
    }
}

```

In the above, the class creates a **stateful** object. It stores state.

## Why Functional?

State is represented by pure data-objects (no methods).
This reduces the need for classes, since objects don't have methods and don't require extending.
Less classes and extensions means less complexity.
There is much less of a need for objects to reference other objects, meaning less errors, and easier tracking of changes to state.
State changes are immutable ... `e.g. newState = myFunction(state)`, again meaning less errors.

## The Functional Frontend

The Functional Frontend separates State from Function.

The function in this case is that which generates the **view** in entirity - let's call it `mainComponent`.

This could be expressed with something like...

```

const state = { ... };

const view = mainComponent(state);

display(view);

```

The `mainComponent` calls child component functions, passing in `state`. Those components in turn calls the next and so on. 
Each component returns a view, which finally returns the whole view.

Of course our application is not static. Events trigger changes in state, which in turn trigger a change in view.

Functions that alter state (or produce other side-effects) are generally known as **actions**. 

Our application can now be expressed in the following way...

```

const initialState = { ... };

app(initialState, mainComponent, actions);

```

or even `app({ ... }, mainComponent, actions);`

There is no `displayView`. Instead `app` runs the `displayView` from within. `app` also manages the functions used to generate the new state. Whenever the state is updated, `app` reruns the `displayView` passing in the new state.

In the above, `app` is responsible for rendering the components into the view, and also re-rendering the view each time the state changes. Note that `initialState` is passed into `app`, and then `app` immutably manages the state-injection process from there on.

React-Fn is an alternative to something like React + Redux and in particular simplifies the _Redux-y_ part.

Where Redux uses reducers to update state, React-fn uses utilities called `updateState` and `updateMulti`.

`updateState` lets developers update a specific node in the state-tree.  
`updateMulti` lets developers update multiple nodes in the state-tree.

If state is 

```

{
  users: {
    bob: {
      greeting: 'hi there'
    }
  }
}

```

You can easily update state.bob.greeting by first creating an action...

```javascript

export const updateGreeting = (fn) => (user, newGreeting) => {
  return fn.updateState(`users/${user}/greeting`, newGreeting);
}

```

Import the action into actions...

```javascript

import { updateGreeting } from './updateGreeting/updateGreeting.action'

export const actions = (fn) => {
  updateGreeting: updateGreeting(fn)
}

```

And then call the action from the component...

```jsx

export const TheBobComponent = ({ state, actions}) => (
  <p>{ state.users.bob + ' says ' + state.users.bob.greeting }</p>
  <button onClick = { () => actions.changeGreeting('bob', 'Yo Whaddupp!') }>change greeting</button>
);

```

When the button is clicked, the app is re-rendered with the new state.


