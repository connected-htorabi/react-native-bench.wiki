When we write custom hooks or components, they most likely have some way to keep track of the internal state. With the state reducer pattern, we give control to the user of our custom hook/component on how the state is updated internally.

The technical term for this is called "inversion of control”. It means a system that allows the user to control how things work internally within your API.

The typical flow for communicating updates to the user of your custom hook or component looks like this:

<img src="https://github.com/connected-htorabi/react-native-bench/blob/main/images/wiki%20-%20state%20reducer%201.png" width="400" />

And within your custom hook, you call `useState` or `useReducer` or `setState` to update state internally. Once the update is made, the new state value is communicated to the user.

With the state reducer pattern, there’s a significant change in how internal state updates are made.
Here’s an illustration:

<img src="https://github.com/connected-htorabi/react-native-bench/blob/main/images/wiki%20-%20state%20reducer%202.png" width="400" />

With state reducers, what’s important to note is that before we make any internal state update, we send our proposed changes over to the user. If the user is okay with the changes, we go ahead and update state with our proposed changes. If they need to override a state change, they can do that as well.
