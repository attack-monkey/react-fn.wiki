A logical folder structure will make big applications easy to manage.

A good starting point is something like...

```

src
  components
    first-component
      first-component.component.js
    shared
  actions
    actions.js
    do-thing.action.js
  state
    state.js

```

Notes
- **actions** consists of a main actions.js folder which imports the other actions into a single actions object.
- **state** just consists of a state.js file for defining the initial state of the application.

## Components

**components** consists of a component tree structure based on the shape of the application.

**components** also has a shared folder for reusable components.

Each component should have it's own folder with at least a .component.js file inside. If a component has child components, then the child component folders simply nest in the parent folder.

eg.

```

components
  first-component
    first-component.component.js
    child
      child.component.js

```
Components may also utilise functions that transform data in some way, usually for a UI reason. Such functions are not actions since they don't update state or cause any side-effects. 

If there are a small number of simple functions, then consider using a .fns.js file in your component folder.

```

components
  first-component
    first-component.component.js
    first-component.fns.js
    child
      child.component.js

```

If the functions are large or make sense to split out, then create multiple .fn.js files

eg.

```

components
  first-component
    first-component.component.js
    do-this.fn.js
    and-this.fn.js
    child
      child.component.js

```

If functions are reusable across the application, then create a functions directory at the same level as components, actions, state, etc. an place the .fn.js files inside.

```

actions
state
components
  first-component
    first-component.component.js
    do-this.fn.js
    child
      child.component.js
functions
    and-this.fn.js

```

## Actions and Functions

Since actions and functions are less likely to nest, they probably don't require a folder for each action / function, however there may be times where extra structure is required.

## actions.js and state.js

The actions folder has a file called actions.js which imports all the individual actions and then exports the actions object.

The state folder has a file called state.js which simply exports the starting state of the application.