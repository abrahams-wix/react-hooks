# React hooks

A personal collection of reusable React hooks. Copy the hook you need into your project's `src/hooks/` directory.

## useMousePosition

[`useMousePosition`](hooks/useMousePosition.js) returns the mouse coordinates in pixels relative to the viewport. Both values start as `null` until the mouse moves. The hook removes its event listener when the component unmounts.

For example, in `src/MouseReadout.jsx`:

```jsx
import { useMousePosition } from "./hooks/useMousePosition";

export function MouseReadout() {
  const { x, y } = useMousePosition();
  if (x === null) return <p>Move your mouse to see its position.</p>;
  return <p>Mouse position: ({x}, {y})</p>;
}
```
