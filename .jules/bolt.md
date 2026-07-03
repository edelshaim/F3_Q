## 2024-05-21 - Optimization of large static assets
**Learning:** Loading large, static JSON files (like 300KB) statically at the top of a React file forces the bundler to include it in the main chunk, significantly slowing down initial load time.
**Action:** Use dynamic imports (e.g., `await import('./data.json')`) inside event handlers when the data is not immediately needed on initial render. This allows Vite to automatically code-split the JSON into a separate chunk.

## 2024-07-03 - Timer Precision & Memory Leaks
**Learning:** Frequent React state updates for UI components that don't need real-time precision (e.g., updating a Minute-based clock every second) cause unnecessary re-renders. Furthermore, `setInterval` often drifts due to background tab throttling in modern browsers.
**Action:** Use a recursive `setTimeout` to recalculate exactly how much time is left until the next relevant boundary (like the next full minute) and only update state then. This both drastically reduces re-renders and eliminates timer drift.
