React-Fn is a functional approach to React.

Which in short means:
- All components are functional - with very little logic in them.
- Components do not hold any state information.
- State instead is stored in one place as a pure javascript object.
- State can only be updated through Actions.

This causes an elegant separation of components / state / actions.

Instead of components storing their own state and methods (logic), they simply take in state and actions.
The only logic is how they use state to display something.

Actions are also passed into components, and are the only way that a component can alter state. Actions are where all the logic resides.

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

// actions have access to the fn utilities such as updateState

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

