# HYP UI/UX Framework

Welcome to the official documentation for the **HYP UI/UX framework**.

HYP is built on **Bio/Living Architecture**, a paradigm shift and evolution beyond traditional reactive frameworks. Instead of relying on static component trees and manual state synchronization, HYP treats the UI as a **living entity**. It uses functional components built with hyperscript to create highly dynamic, performant, and maintainable user interfaces, with actors that bring them to life.

## Core Philosophy

At its foundation, HYP utilizes functional components and the hyperscript `h()` function to define UI elements. This ensures that views are pure, predictable, and easy to compose.

To manage the complexity of modern user interfaces, HYP introduces two distinct conceptual layers:

* **The Triad** — UI orchestration
* **The Actors** — state, actions, reactions, and interactivity

---

## The Triad: UI Orchestration

The Triad is responsible for orchestrating the UI lifecycle, managing the component tree, and ensuring that rendering is efficient and predictable.

It consists of three core functions:

### Executor: `e()`

The Executor is responsible for the immediate execution and rendering of UI components. It takes functional component definitions and translates them into actual DOM elements, handling initial mounting and direct rendering operations.

### Organiser: `o()`

The Organiser manages the structure, layout, and composition of the component tree. It handles the logical grouping of components, manages context propagation, and ensures that the UI hierarchy remains consistent and well structured as the application scales.

### Scheduler: `s()`

The Scheduler coordinates updates, batching, and the timing of UI re-renders. By intelligently queuing and prioritizing state changes, the Scheduler helps the UI update smoothly without unnecessary blocking or rendering work.

---

## The Actors: State, Reactivity, and Interactivity

While the Triad handles structural and rendering orchestration, the Actors are what make the application **alive**. They manage state, perform actions, handle side effects, and process user interactions.

### Actor: `a()`

The Actor is the core entity responsible for state, actions, and lifecycle logic. It encapsulates the data and business rules of a specific part of the application, acting as the single source of truth for that domain.

### Reactor: `r()`

The Reactor responds to state changes and triggers derived effects. When an Actor's state or actions are updated, the Reactor observes these changes and determines which immediate derived effects, such as API calls, local-storage updates, or derived-state calculations, need to be executed.

### Interacter: `i()`

The Interacter handles external actions such as user input, DOM events, and other interactions. It bridges the physical DOM events—such as clicks, keystrokes, and scrolling—with the logical state of Actors, translating user actions into meaningful state changes.

---

## Getting Started

HYP is designed to work with modern JavaScript runtimes, including **Node.js, Deno, and Bun**. Support for **Deno Deploy (DO)** is under development.

### Installation

#### Deno

You can import HYP directly into a Deno project using JSR:

```typescript
import { h, e, o, s, a, r, i } from "jsr:@ikdao/hyp";
```

#### Node.js / Bun

Install HYP using npm:

```bash
npm install @ikdao/hyp
```

Then import it from JavaScript or TypeScript:

```javascript
import { h, e, o, s, a, r, i } from "@ikdao/hyp";
```

---

## Browser Usage

HYP can also be used directly in the browser with an ESM-compatible CDN.

### Using esm.sh

```html
<script type="module">
  import { h, e, o, s, a, r, i } from "https://esm.sh/@ikdao/hyp";

  const vnode = h("div", { class: "box" }, "Hello HYP");

  console.log(vnode);
</script>
```

### Using jsDelivr

```html
<script type="module">
  import { h, e, o, s, a, r, i } from "https://cdn.jsdelivr.net/npm/@ikdao/hyp/+esm";

  const vnode = h("div", { class: "box" }, "Hello HYP");

  console.log(vnode);
</script>
```

> **Note:** Make sure the CDN URL matches the package's published ESM entry point.

---

## Reporting Bugs

Found a bug or unexpected behavior?

[[Report an issue on GitHub](https://github.com/ikdao/hyp/issues)](https://github.com/ikdao/hyp/issues)

When reporting a bug, include:

* A clear description of the problem
* Steps to reproduce it
* Expected behavior
* Actual behavior
* Relevant code or a minimal reproduction
* Runtime and browser versions, when applicable

---

## License

HYP is distributed under the **Zero One One Self License (011SL)**.

[[Read the 011SL license](https://legal.ikdao.org/license/011sl)](https://legal.ikdao.org/license/011sl)