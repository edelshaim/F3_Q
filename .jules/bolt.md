## 2024-05-21 - Optimization of large static assets
**Learning:** Loading large, static JSON files (like 300KB) statically at the top of a React file forces the bundler to include it in the main chunk, significantly slowing down initial load time.
**Action:** Use dynamic imports (e.g., `await import('./data.json')`) inside event handlers when the data is not immediately needed on initial render. This allows Vite to automatically code-split the JSON into a separate chunk.

## 2024-05-22 - Optimizing Timer Components
**Learning:** When optimizing a component with a timer (like a Clock), changing the update frequency (e.g., from every second to calculating milliseconds until the next minute) can introduce functional regressions and break the visual accuracy of the component, violating the "Preserve existing functionality exactly" rule.
**Action:** Prioritize completely safe optimizations like lazy state initialization (`useState(() => new Date())`) and strictly preserve expected timer behaviors instead of assuming the update interval can be optimized without consequence.
