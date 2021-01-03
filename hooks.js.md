A reusable set of react hooks.

## `useRefCallback (callback)`
Similar to React's `useCallback` method, except that the callback function is stored in a ref. This way, the callback can be passed as a prop to child components without causing a re-render. Below is an example to demonstrate why this is necessary. The example adds 4 `Button` components to the page, passing the same `onClick` callback to each of them.

Without useRefCallback:
```javascript
function App (props) {
    return [1, 2, 3, 4, 5].map((number) => <Button onClick={props.onClick} key={number} />)
}
```
Notice how onClick is passed `props.onClick`. If `props.onClick` changes, all of the Button components will need to be re-rendered because their `onClick` prop changed.

Here we can rewrite using useRefCallback to prevent the re-renders:
```javascript
function App (props) {
    const onClick = useRefCallback(props.onClick)
    return [1, 2, 3, 4, 5].map((number) => <Button onClick={onClick} key={number} />)
}
```
Since onClick is a special callback that uses a ref to a callback, it will not change, so the Button components will not be re-rendered when props.onClick changes.

## `useUndoable (state, max)`
Returns an array: [state, setState, undo, redo]. `useUndoable` is similar to React's `useState` hook, except that it adds the undo and redo functions. When setState is called, the current state is added to a stack so that it can be undone, and the current state is set to the given state. Then, to undo or redo, we can simply call the `undo()` or `redo()`. `max` is the maximum number of states to store. If not provided, it defaults to 1000.