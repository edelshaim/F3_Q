## 2024-05-18 - Clock Component Lazy State Initialization

**Learning:** Found a Clock component (`src/components/Clock.tsx`) updating every second via `setInterval`, where `useState(new Date())` was unnecessarily allocating a new `Date` object on *every single render*.
**Action:** Applied lazy state initialization `useState(() => new Date())` so the initial Date object is only created once on mount, rather than repeatedly and immediately discarded on every subsequent re-render.
