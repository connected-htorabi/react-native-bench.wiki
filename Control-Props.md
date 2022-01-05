Let's assume a user of the expandable component that we built in the previous section loops through an array of objects to render multiple instances of the `Expandable` component with its children. The problem with the previous implementation is that if the user clicks on multiple headers, they all will be expanded. What if the expected behaviour is that only one item should be expanded at a time?

If we want to make `Expandable` a controlled component, then we need to accept a prop that defines the expanded value externally.

First, we will check if the control prop `shouldExpand` exists. If it does, then the component is a controlled component, i.e., expanded managed externally.

```
// Expandable.js
const Expandable = ({
  shouldExpand, // 👈 take in the control prop
  ...otherProps
}) => {
  // see check 👇
  const isExpandControlled = shouldExpand !== undefined
  ...

}
```

Before, we passed along the `expanded` and `toggle` values from the internals of the Expandable component. If the component is controlled, we want `expanded` to return the `shouldExpand` prop passed in by the user. We can extract this behaviour into a `getState` variable defined below:

```
// Expanded.js
...
const getState = isExpandControlled ? shouldExpand : expanded
...
```

where `shouldExpand` is the user’s control prop and `expanded` is our internal state.

Similarly, we can introduce a separate variable `getToggle` defined below:

```
// Expandable.js
 ...
  const getToggle = isExpandControlled ? onExpand : toggle
...
```

If the component is controlled, we return the `onExpand` prop which is a user-defined callback. If not, we return our internal implementation, toggle. With these done, here’s the value communicated to the child elements:

```
...  
const value = useMemo(() => ({ expanded: getState, toggle: getToggle }), [
    getState,
    getToggle
  ])
```
`getState` and `getToggle` are both used to get the desired expanded state and toggle function depending on whether the component is controlled or not.

One more cleanup to do: When the component wasn’t controlled, the `onExpand` prop was a user-defined function invoked after every state change. That’s not going to be relevant if the component is controlled. Now, the user handles the toggle function themselves when the component is controlled. They can choose to do anything in the callback with the already controlled state value too.`

Therefore, we need to make sure the `useEffect` call doesn’t run when the component is controlled.

```
// Expandable.js
... 
useEffect(
    () => {
	// run only when component is controlled
      if (!componentJustMounted && !isExpandControlled) {
        onExpand(expanded)
        componentJustMounted.current = false
      }
    },
    [expanded, onExpand, isExpandControlled]
  )
...
```

Final result:

```
import Header from './Header'
import Icon from './Icon'
import Body from './Body'
import React, { createContext, useState, useCallback, useRef, useEffect, useMemo } from 'react'
import './Expandable.css'

export const ExpandableContext = createContext()
const { Provider } = ExpandableContext

const Expandable = ({ children, onExpand, className = '',
  shouldExpand,
  ...otherProps
}) => {
  const isExpandControlled = shouldExpand !== undefined
  const [expanded, setExpanded] = useState(false)
  const toggle = useCallback(
      () => setExpanded(prevExpanded => !prevExpanded),
      []
    )
  const getToggle = isExpandControlled ? onExpand : toggle
  const componentJustMounted = useRef(true)
  useEffect(
    () => {
      if (!componentJustMounted && !isExpandControlled) {
        onExpand(expanded)
        componentJustMounted.current = false
      }
    },
    [expanded, onExpand, isExpandControlled]
  )
  const getState = isExpandControlled ? shouldExpand : expanded
  const combinedClassNames = ['Expandable', className].join('')
  const value = useMemo(() => ({ expanded: getState, toggle: getToggle }), [
    getState,
    getToggle
  ])
    return (
    <Provider value={value}>
      <div className={combinedClassNames} {...otherProps}>
        {children}
      </div>
    </Provider>
  )
}

export default Expandable
```

And this is how we use the controlled props:

```
import React, { useState } from 'react'
import './App.css'
import Expandable from './components/Expandable'

const information = [
  {
    header: 'First Header',
    note: 'First Note'
  },
  {
    header: 'Second Header',
    note: 'Second Note'
  },
  {
    header: 'Third Header',
    note: 'Third Note'
  }
]

function App () {
  const [activeIndex, setActiveIndex] = useState(null)
  const onExpand = evt => setActiveIndex(evt.target.dataset.index)

  return (
    <div className='App'>
      {information.map(({ header, note }, index) => (
        <Expandable
          shouldExpand={index === +activeIndex}
          onExpand={onExpand}
          key={index}
        >
          <Expandable.Header
            style={{ color: 'red', border: '1px solid teal' }}
            data-index={index}
          >
            {header}
          </Header>
          <Icon />
          <Body>{note}</Expandable.Body>
        </Expandable>
      ))}
    </div>
  )
}


export default App
```