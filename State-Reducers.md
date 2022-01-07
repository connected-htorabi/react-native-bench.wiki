When we write custom hooks or components, they most likely have some way to keep track of the internal state. With the state reducer pattern, we give control to the user of our custom hook/component on how the state is updated internally.

The technical term for this is called "inversion of control”. It means a system that allows the user to control how things work internally within your API.

The typical flow for communicating updates to the user of your custom hook or component looks like this:

<img src="https://github.com/connected-htorabi/react-native-bench/blob/main/images/wiki%20-%20state%20reducer%201.png" width="400" />

And within your custom hook, you call `useState` or `useReducer` or `setState` to update state internally. Once the update is made, the new state value is communicated to the user.

With the state reducer pattern, there’s a significant change in how internal state updates are made.
Here’s an illustration:

<img src="https://github.com/connected-htorabi/react-native-bench/blob/main/images/wiki%20-%20state%20reducer%202.png" width="400" />

With state reducers, what’s important to note is that before we make any internal state update, we send our proposed changes over to the user. If the user is okay with the changes, we go ahead and update state with our proposed changes. If they need to override a state change, they can do that as well.

### Refactoring to useReducer
In the first step, we are going to refactor our custom hook to use `useReducer` instead of `useState`. Everything stays the same except the state which is changed to an object instead of just a boolean value; like this: {expanded: true || false}.

```
// useExpanded.js
export default function useExpanded (initialExpanded = false) {
  const initialState = { expanded: initialExpanded }
  ...
}
```

Once we do that, we’ll invoke `useReducer` to manage the state.

```
// useExpanded.js 
// before 
  ...
 const [expanded, setExpanded] = useState(initialExpanded)

// now 
const [{ expanded }, setExpanded] = useReducer(internalReducer, initialState)
...
```
`useReducer` is typically called with a reducer and an initial state value. Note that setExpanded returned from the `useReducer` call now works as a dispatcher.

### Reducers
With the useReducer call in place, we need to actually write the reducer used within the call, i.e., internalReducer

Here’s the implementation:

```
// useExpanded.js 
const internalReducer = (state, action) => {
  switch (action.type) {
    case useExpanded.types.toggleExpand:
      return {
        ...state,
        expanded: !state.expanded //toggle expand state property
      }
    case useExpanded.types.reset:
      return {
        ...state,
        expanded: action.payload // reset expanded with a payload
      }
    default:
      throw new Error(`Action type ${action.type} not handled`)
  }
}

export default function useExpanded (initialExpanded = false) {
const [{ expanded }, setExpanded] = useReducer(internalReducer, initialState)
...
}
```

To stay consistent and prevent unwanted typos, the available types for the `useExpanded` custom hook are centralized within the same file.
```
// useExpanded.js
...
useExpanded.types = {
  toggleExpand: 'EXPAND',
  reset: 'RESET'
}
```

Having completed this refactor, we need to implement the actual state reducer pattern.

Right now, the custom hook is invoked like this:

```
// user's app 
...
const { expanded, toggle, reset, resetDep} = useExpanded(false)
```

Where the value passed to `useExpanded` is the initial expanded state.

We need to communicate our internal state changes to the user. The way we’ll do this is by accepting a second parameter, the user’s own reducer.

For example:

```
// user's app
function App () {
  const { expanded, toggle, reset, resetDep } = useExpanded(
    false,
    appReducer // 👈 the user's reducer
  )
...
}
```