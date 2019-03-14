## Functional vs Object Oriented

The big difference between a Functional Program and an Object Oriented one is the treatment of state and functions.

In a functional program state and function is separate...

```javascript

function increment(state) {
  return state + 1;
}

const state = 0;
const newState = increment(state); // 1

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
Since objects don't have methods, they don't usually need classes or require extending.
Less classes and extensions means less complexity.
There is much less of a need for objects to reference other objects, meaning less errors, and easier tracking of changes to state.
State changes are immutable ... `e.g. newState = myFunction(state)`, again meaning less errors. Finally in app-wide FP state is stored in a single state object, which makes it easy to see how the entire application state changes over time. In app-wide OOP state is stored in many different objects - making it nearly impossible to get an idea of the entire state. 

## The Functional Frontend

The Functional Frontend separates State from Function.

The function in this case is that which generates the **view** in entirety - let's call it `mainComponent`.

This could be expressed with something like...

```

const state = { ... };

const view = mainComponent(state);

display(view);

```

Note how state represents the entire state of the application. That means at any point a developer can see what's going on holistically (at the application level).

The `mainComponent` takes in state and returns the view.

Of course an application is not static. Events trigger changes in state, which in turn trigger a change in view.

Functions that alter state (or produce other side-effects) are generally known as **actions**. 

Our application can now be expressed in the following way...

```

const initialState = { ... };

app(initialState, mainComponent, actions);

```

There is no `displayView`. Instead `app` runs the `displayView` from within. Whenever the state is updated, `app` reruns the `displayView` passing in the new state.

In the above, `app` is responsible for rendering the components into the view, and also re-rendering the view each time the state changes. Note that `initialState` is passed into `app`, and then `app` manages the state-injection process from there on.

This is essentially how React-Fn works