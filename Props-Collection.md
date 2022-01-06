A props collection is a collection of “common props” associated with a custom hook or component. For example in the `Expandable` component, regardless of the UI solution the user decides to go for, they’ll always need an `onClick` handler for the “toggle element” and perhaps `aria-expanded` for accessibility.

```
const { toggle, expanded } = useExpanded()
// user 1. 
<button onClick={toggle} aria-expanded={expanded}>Click to view</button>
// user 2. 
<div onClick={toggle} aria-expanded={expanded}>Another example</div>
// user 3. 
<img onClick={toggle} aria-expanded={expanded} alt="first image in carousel"/> 
```

In order to prevent the users from writing these props every single time, we can create a new memoized object Within `useExpanded` called `togglerProps`, which includes the `onClick` and `aria-expanded` properties.

We’ll then expose the `togglerProps` from the custom hook via the returned value variable

```
import { useCallback, useMemo, useState } from 'react'

export default function useExpanded () {
  const [expanded, setExpanded] = useState(false)
  const toggle = useCallback(
    () => setExpanded(prevExpanded => !prevExpanded),
    []
  )
  const togglerProps = useMemo(
    () => ({
      onClick: toggle,
      'aria-expanded': expanded
    }),
    [toggle, expanded]
  )

  const value = useMemo(() => ({ expanded, toggle, togglerProps }), [
    expanded,
    toggle,
    togglerProps
  ])

  return value
}
```