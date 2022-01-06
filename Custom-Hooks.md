In this section, we want to expose the “expand” functionality of the `Expandable` component via a custom hook. Instead of having the logic for managing the `expanded` state in the `Expandable` component that returns a Provider, we can just export two custom hooks.

The `useExpanded` custom hook will now handle the logic for the expanded state variable, and `useEffectAfterMount` will handle the logic for invoking a callback only after mount.

```
// useExpanded.js
import { useCallback, useMemo, useState } from 'react'

export default function useExpanded () {
  const [expanded, setExpanded] = useState(false)
  const toggle = useCallback(
    () => setExpanded(prevExpanded => !prevExpanded),
    []
  )

  const value = useMemo(() => ({ expanded, toggle }), [expanded, toggle])

  return value
}
```

We have wrapped this functionality in a `useExpanded` function (custom hook) which returns the value we previously had in a context Provider.

We’ll do something similar with the `useEffectAfterMount` custom hook as shown below:

```
// useEffectAfterMount.js
import { useRef, useEffect } from 'react'

export default function useEffectAfterMount (cb, deps) {
  const componentJustMounted = useRef(true)
  useEffect(() => {
    if (!componentJustMounted.current) {
      return cb()
    }
    componentJustMounted.current = false
  }, deps)
}
```

The only difference here is that `useEffectAfterMount` doesn’t return any value. Rather, it invokes the `useEffect` hook. To make this as generic as possible, the custom hook takes in two arguments, the callback to be invoked after mount, and the array dependencies on which the `useEffect` function relies.

Also, note that `return cb()` is written to handle unsubscriptions by returning whatever is returned by the callback.

The consumer imports our `useExpanded` custom hook and invokes the function to retrieve `expanded` and `toggle`.

With these values, we provide the logic and let the user render whatever UI they want.

Usage Examples:

```  
function App () {
  const { expanded, toggle } = useExpanded()	

  useEffectAfterMount(
    () => {
      console.log('user can perform any side effect here')
    },
    [expanded]
  )
  return (
    <div>
      <button onClick={toggle}>Click Here</button>
      {expanded ? <p>some text</p> : null}
    </div>
  )
}
```