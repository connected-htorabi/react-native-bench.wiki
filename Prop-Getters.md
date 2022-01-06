There is a difference between the props collection pattern and the prop getters pattern. While props collection relies on providing an object, prop getters expose functions that can be invoked to create a collection of props.

Because functions can be customized, using a prop getter allows for more flexible use cases.

Let’s start by refactoring the previous solution to use a props getter:

```
// before 
  const togglerProps = useMemo(
    () => ({
      onClick: toggle,
      'aria-expanded': expanded
    }),
    [toggle, expanded]
  )

// now 
  const getTogglerProps = useCallback(
    () => ({
      onClick: toggle,
      'aria-expanded': expanded
    }),
    [toggle, expanded]
  )
```

Instead of `togglerProps`, we now create a memoized function, `getTogglerProps`, that returns the same props collection.

We’ll expose this via the returned value variable within the `useExpanded` hook as shown below

```
export default function useExpanded () {
  ...
  const getTogglerProps = useCallback(
    () => ({
      onClick: toggle,
      'aria-expanded': expanded
    }),
    [toggle, expanded]
  )
  //👇
  const value = useMemo(() => ({ expanded, toggle, getTogglerProps }), [
    expanded,
    toggle,
    getTogglerProps
  ])
  return value
}
```

And this is how the props collection is consumed:

```
// before 
<button {...togglerProps}>Click Here</button>
// now 
<button {...getTogglerProps()}>Click Here</button>
```

### Passing Additional Props to Prop Getters
With the prop getter, `getTogglerProps`, we can cater to other props the user may be interested in passing down to the toggle element. Let's say a user wants to pass `id` and `aria-label`. Since these are still part of the "toggler props", though not common enough to make them a part of the default props collection, we could allow for the following usage:

```
<button
        {...getTogglerProps({
          id: 'my-btn-id',
          'aria-label': 'custom toggler'
        })}
      >
      Click Here
</button>
```

And in our `useExtended` hook we can extend the `getTogglerProps` function to handle this use case:

```
...  
const getTogglerProps = useCallback(
    ({ ...customProps }) => ({
      onClick: toggle,
      'aria-expanded': expanded,
      ...customProps
    }),
    [toggle, expanded]
  )
```