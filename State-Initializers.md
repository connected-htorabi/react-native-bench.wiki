The state initializer pattern exists to make it easy for the consumer of your custom hook to set the "value of state".

Note that the state initializer pattern doesn’t give full control over setting the "value of the state" every single time. It mostly allows for setting the initial state resetting it.

In our implementation of the custom hook, we’ve done the following:
```
export default function useExpanded () {
    // 👇
	const [expanded, setExpanded] = useState(false)
	...
}
```

We’ve assumed that the initial state passed to the `useState` call will be false every single time. That may not be the case. Let’s have this value controllable from an argument the user can pass in. Let’s call this parameter `initialExpanded` as seen below:
```
export default function useExpanded (initialExpanded = false) {
  const [expanded, setExpanded] = useState(initialExpanded)
  ...
  return value
}
```

### Resetting the State

Users should also be able to reset the state to the initial state at any point in time, i.e., a reset callback they can invoke to reset the state to the initial default state they provided.

Here’s the implementation:
```
export default function useExpanded (initialExpanded = false) {
  const [expanded, setExpanded] = useState(initialExpanded)
  const reset = useCallback(
    () => {
      // 👇
      setExpanded(initialExpanded)
    },
    [initialExpanded]
  )
  ...
}
```
The reset function calls `setExpanded` with the `initialExpanded` value to reset the state back to the initial state supplied by the user.
However, there is still one more step. What if the user wants to perform some cleanup/side effect after a reset?

One solution is a state value to be set whenever the user invokes the reset callback. The state value will keep track of how many times a reset has been made.

If we increment the counter variable every time a reset is made, we can expose this as a reset dependency as it only changes when an actual reset is carried out.

```
import { useCallback, useMemo, useState, useRef } from 'react'

export default function useExpanded (initialExpanded = false) {
  const [expanded, setExpanded] = useState(initialExpanded)
  const toggle = useCallback(
    () => setExpanded(prevExpanded => !prevExpanded),
    []
  )

  const resetRef = useRef(0)
  const [resetDep, setResetDep] = useState(0)
  const reset = useCallback(
    () => {
      setExpanded(initialExpanded)
     setResetDep(resetDep => resetDep + 1)
    },
    [initialExpanded]
 )

  const getTogglerProps = useCallback(
    ({ onClick, ...props }) => ({
      'aria-expanded': expanded,
      onClick: toggle,
      ...props
    }),
    [toggle, expanded]
  )

const value = useMemo(
    () => ({
      expanded,
      toggle,
      getTogglerProps,
      reset,
      resetDep
    }),
    [expanded, toggle, getTogglerProps, reset, resetDep]
 )

  return value
}

```


