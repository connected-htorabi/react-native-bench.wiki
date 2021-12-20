A compound component is composed of two or more separate components. The main component is usually called the **parent**, and the separate composed components, **children**. The children cannot be used without the parent.

Let's create an `Expandable` component with a clickable `header` that toggles the display of an associated `body` of content.

### Designing the API

```
<Expandable>
    <Header>Header</Header>
    <Icon/>
    <Body>Content goes here</Body>
</Expandable>
```
```
- components
    Body.js
    Expandable.js
    Header.js
    Icon.js
App.js
Index.js
```
The parent component keeps track of the state through a boolean variable:

```
// state 
{ expanded: true || false }
```

In order to hold the component state, let's create a context object and expose the expanded prop through the Provider component. In addition to the expanded prop, let's expose a function callback as well to toggle the value of the expanded state prop.

The Provider should expose the state value _expanded_ and a toggle function to update the state. The toggle function invokes `setExpanded`, which is the actual updater function returned from the `useState` call

The result is the following code in a file called `Expandable.js`:

```
import React, { createContext, useState } from 'react'

export const ExpandableContext = createContext()
const { Provider } = ExpandableContext

const Expandable = ({children}) => {
  const [expanded, setExpanded] = useState(false)
  const toggle = setExpanded(prevExpanded => !prevExpanded)
  return <Provider>{children}</Provider>
}

export default Expandable
```
### Prevent Unnecessary Renders (useCallback and useMemo)

We can prevent potential performance problems by **_memoizing_** the `toggle` callback function through `useCallback`.

We also need `useMemo` to prevent `Provider` from rerendering its children. It takes a callback that returns the object value `{expanded, toggle}`. The memoized value will not change unless the dependencies change.

```
import React, { createContext, useState, useCallback } from 'react'

export const ExpandableContext = createContext()
const { Provider } = ExpandableContext;

const Expandable = ({children}) => {
  const [expanded, setExpanded] = useState(false);

  const toggle = useCallback(
    () => setExpanded(prevExpanded => !prevExpanded),
    []
  );

  const value = useMemo(
	() => ({ expanded, toggle }), 
	[expanded, toggle]
  )
  return <Provider value={value}>{children}</Provider>
  };

export default Expandable
```

### Handling State Change Callbacks

It's a good practice to allow the consumer of our component to attach any custom logic to be run after a state update, For example:

```
const doSomething = ({expanded}) => {
  // do something after being expanded
}
<Expandable onExpanded={doSomething}>
 ... 
</Expandable>
```

An **incorrect solution** is to have a code like this:

```
useEffect(() => {
  props.onExpanded(expanded)
}, [expanded])
```

The problem is that the callback function will also be invoked when the component mounts which we don't want.

Another **incorrect solution** is to have a code like this:

```
let componentJustMounted = true
useEffect(
    () => {  
      if(!componentJustMounted) {
        props.onExpand(expanded)
        componentJustMounted = false
      }
    },
    [expanded]
  )
```

The problem with this approach is that whenever the function component rerenders (due to a state or prop change), the componentJustMounted value will be reset to `true` again. Therefore, the user callback `onExpand` will never be invoked.

### Preventing Invocation Upon Mount (**useEffect** and **useRef**)
In order to fix the problems above, we can use the `useRef` hook to ensure that a value stays the same throughout component’s entire lifetime.

`useRef` returns a ref object, and the value stored in the object may be retrieved from the current property, ref.current

Now, whenever there’s a state or prop change, the value in the ref object remains the same

```
import React, { createContext, useState, useCallback, useRef, useEffect, useMemo } from 'react'

export const ExpandableContext = createContext()
const { Provider } = ExpandableContext

const Expandable = ({ children, onExpand }) => {
  const [expanded, setExpanded] = useState(false)
  const toggle = useCallback(
    () => setExpanded(prevExpanded => !prevExpanded),
    []
  )
  const componentJustMounted = useRef(true)
  useEffect(
    () => {
    if (!componentJustMounted.current) {
        onExpand(expanded)
      }
     componentJustMounted.current = false
    },
    [expanded]
  )
  const value = useMemo(
   () => ({ expanded, toggle }), 
   [expanded, toggle]
  )
  return (
    <Provider value={value}>
        {children}
    </Provider>
  )
}

export default Expandable
```

### Building the Compound Child Components

The three child components of the `Expandable` component need to consume values from the context object created in `Expandable.js`

#### The `Header` Child
```
//Header.js
import React, { useContext } from 'react'
import { ExpandableContext } from './Expandable'

const Header = ({children}) => {
  const { toggle } = useContext(ExpandableContext)
  return <div onClick={toggle}>{children}</div>
}
export default Header
```

#### The `Body` Child
```
// Body.js
import { useContext } from 'react'
import { ExpandableContext } from './Expandable'

const Body = ({ children }) => {
  const { expanded } = useContext(ExpandableContext)
  return expanded ? children : null
}
export default Body
```

#### The `Icon` Child
```
import { useContext } from 'react'
import { ExpandableContext } from './Expandable'

const Icon = () => {
  const { expanded } = useContext(ExpandableContext)
  return expanded ? '-' : '+'
}
export default Icon
```