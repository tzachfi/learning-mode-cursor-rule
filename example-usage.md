# Using Learning Mode With a Plan

Learning Mode shines brightest when you aren't just guessing what to build next, but following a structured plan. Here is an example of how a session looks when you use an AI-generated plan as your roadmap.

## 1. The Setup (The Plan)

First, you asked the AI to help you design a feature, and you saved the output in your project as `docs/cart-plan.md`.

**`docs/cart-plan.md`**

```text
# Shopping Cart Implementation Plan

## Phase 1: Global State (Zustand)
- Create `useCartStore`.
- State: `items` (array of CartItem).
- Actions: `addItem`, `removeItem`, `clearCart`.

## Phase 2: Cart UI Component
- Create a slide-out drawer component.
- Map over `items` to display them.
- Calculate and display the total price.
```

## 2. The Execution (The Chat Session)

**You:**

```text
@docs/cart-plan.md
Task: Scaffold Phase 1 of the cart plan in learning mode.
Deliver: scaffold + numbered TODO(you) comments. I will implement top-to-bottom.
```

**Cursor AI:**

```text
I have set up the file structure for Phase 1 in src/store/useCartStore.ts.
```

```typescript
import { create } from 'zustand';

export interface CartItem {
  id: string;
  name: string;
  price: number;
  quantity: number;
}

interface CartStore {
  items: CartItem[];
  addItem: (item: CartItem) => void;
  removeItem: (id: string) => void;
  clearCart: () => void;
}

export const useCartStore = create<CartStore>((set) => ({
  // --- Phase 1: Initial State ---
  // TODO(you) 1a: Initialize 'items' as an empty array.

  // --- Phase 1: Actions ---
  addItem: (newItem) => {
      // TODO(you) 1b-1: Check if the item already exists in the 'items' array.
      // TODO(you) 1b-2: If it exists, map over items and increment the quantity.
      // TODO(you) 1b-3: If it does not exist, append newItem to the array.
      // TODO(you) 1b-4: Use zustand's `set()` to update the state.
  },

  removeItem: (id) => {
      // TODO(you) 1c: Use `set()` to filter out the item with the matching id.
  },

  clearCart: () => {
      // TODO(you) 1d: Use `set()` to reset 'items' to an empty array.
  }
}));
```

```text
Let me know when you've filled in the logic or if you need a hint on how Zustand's set function works!
```

*(You implement the logic for addItem but get stuck on how to cleanly update the state array)*

**You:**

```text
I'm stuck on 1b-4. How do I access the current state inside the set() function in Zustand? Hint only.
```

**Cursor AI:**

```text
In Zustand, the set function accepts an updater function. That updater function gives you access to the current state as its first argument (usually called state).

Think about returning a new object that spreads the current state and overwrites the items array.
```

*(You finish the implementation and run your tests)*

**You:**

```text
Tests pass. Review Phase 1.
```

**Cursor AI:**

```text
Reviewing useCartStore.ts:

Logic: Your addItem logic correctly handles duplicates.

Idioms: Spot on using the spread operator to avoid mutating the state directly.

Alignment: Matches the plan perfectly.

You are ready to move on.
```

**You:**

```text
We are done with Phase 1 — clean up learning comments.
```

**Cursor AI:**

```text
(AI removes all TODO(you) comments and Phase headers)

Cleanup complete. Your Zustand store is ready. Let me know when you want to scaffold Phase 2 (The Cart UI)!
```
