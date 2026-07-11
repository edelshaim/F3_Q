## 2024-05-21 - Optimization of large static assets
**Learning:** Loading large, static JSON files (like 300KB) statically at the top of a React file forces the bundler to include it in the main chunk, significantly slowing down initial load time.
**Action:** Use dynamic imports (e.g., `await import('./data.json')`) inside event handlers when the data is not immediately needed on initial render. This allows Vite to automatically code-split the JSON into a separate chunk.
## 2024-05-22 - Lazy State Initialization
**Learning:** Instantiating objects (like `new Date()`) directly inside `useState` causes a new object to be created on every single re-render of the component, even though React discards the new object after the initial render.
**Action:** Always use lazy initialization `useState(() => new Date())` for object instantiation or expensive computations to avoid unnecessary garbage collection and computation during re-renders.
