> ### Render phase vs commit phase. walkmethorugh details about including dom mutation, layout effect, passive effect and browser painting occurs

Here `layout effect is useLayouteffect` and `passive effect is useEffect`.

In React Fiber, the work is divided into **two phases: Render Phase and Commit Phase.**

| Render Phase                                                                | Commit Phase                                              |
| --------------------------------------------------------------------------- | --------------------------------------------------------- |
| React calculates what changes are needed in the UI.                         | React applies those changes to the actual DOM.            |
| React compares the old Fiber tree with the new Fiber tree (reconciliation). | React updates, inserts, or removes DOM elements.          |
| It determines which components need to update.                              | It runs effects and lifecycle-related operations.         |
| It can be paused, resumed, or discarded (in concurrent rendering).          | It is synchronous and cannot be interrupted once started. |
| No actual DOM changes happen here.                                          | Actual DOM changes happen here.                           |


### Simple example

Suppose you update a counter from `0` to `1`.

- **Render Phase:** React calculates that the text `0` needs to change to `1`.
- **Commit Phase:** React updates the actual DOM, and you see `1` on the screen.

**Interview one-liner:** Render phase determines *what needs to change*, while commit phase *applies those changes to the DOM*.

<br>

> ### What is a Passive Effect in React?

A **passive effect** is an effect that runs **after React has committed the DOM changes and the browser has had a chance to paint the UI**.

In React, passive effects are created using `useEffect()`.

```js
useEffect(() => {
  console.log("Passive effect executed");
}, []);
```

<br>
<br>

> ### React Element object vs Fiber node

- React Element aur Fiber Node `dono JavaScript objects hain`, lekin dono ka purpose alag hai
- `React Element` ek `lightweight object` hota hai jo `describe karta hai ki UI` mein kya render karna hai—jaise 
  ```js
  { type: "div", props: { className: "app" } }`; 
  ```
- Jabki `Fiber` Node `React ka internal object` hota hai jo us component ya DOM element ko rendering system mein represent karta hai aur uska `work track karta hai`, jaise parent (`return`), child (`child`), sibling (`sibling`), props, state, update aur rendering-related information.
- Simple words mein, **React Element UI ka blueprint/description hai, aur Fiber Node React ka internal working record hai jiske through React us blueprint ko process, update aur DOM mein commit karta hai**

<br>
<br>

> ### React Reconciliation - Complete Internal Working

#### How React creates the initial DOM (Initial Mount)

Suppose we have this application:

```js
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  return (
    <div className="app">
      <h1>Counter</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

And our HTML contains:

```js
<div id="root"></div>
```

We initialize React:

```js
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"));

root.render(<App />);
```

<br>

#### Stage 1 - `createRoot()` creates React's root infrastructure

You have this:

```js
const root = createRoot(document.getElementById("root"));
```

React receives the actual DOM element:

```js
<div id="root"></div>
```

React now initializes its internal root structure. Two important things are created:

**1. FiberRoot**

This is the root-level object. Manages the React root, including scheduling and root rendering information.

**2. HostRoot Fiber**

Root of the Fiber tree


At this moment, React has initialized its root, but your `App` component has not been rendered yet.

<br>

#### Stage 2 — `root.render(<App />)` schedules the render

Now you execute:

```js
root.render(<App />);
```

**What happens here?**

`<App />` has already been converted by Babel into a `React Element object` representing the `App` component.

Conceptually:

```js
{
  type: App,
  props: {},
  key: null
}
```

React receives this element through `root.render()` and **schedules an update on the HostRoot Fiber**.

Conceptually, React's root update queue now contains the instruction:

> Render this `App` element as the root of my application.

```
FiberRoot
   |
   ↓
HostRoot Fiber
   |
   └── Update Queue
         └── Render <App />
```

React schedules the work for its renderer/reconciler to process.

**Important:** `root.render()` doesn't directly call `App()` and doesn't immediately create all the DOM nodes. It initiates/schedules the rendering process.

<br>

#### Stage 2: React `starts the Render Phase` and processes `App`

Now React starts processing this scheduled work. It enters the **Render Phase**, where it determines what the UI should look like.

<br>

**1. React processes the HostRoot Fiber**

React's work loop starts with the `HostRoot` Fiber. It processes the pending update and gets the React Element Object representing `<App />`.

```js
<App />
```

This element contains information like:

```js
{
  type: App,
  props: {},
  key: null
}
```

<br>

**2. React creates `App` Fiber**

React uses the React Element Object to create a corresponding **Fiber node** for the `App` component.

Conceptually, the Fiber looks something like this:

```js
{
  type: App,
  tag: FunctionComponent,
  pendingProps: {},
  child: null,
  sibling: null,
  return: HostRootFiber
}
```

The `return` pointer represents the parent Fiber, while `child` and `sibling` pointers will help React traverse the tree.

This is a simplified representation, not the exact internal structure.

The important thing is that React now has a Fiber node for `App` that it can process.

```
FiberRoot
   │
   ▼
HostRoot Fiber
   │
   ▼
App Fiber
```

<br>

**3. React executes `App`function**

React now executes the function component through its rendering mechanism:

```js
function App() {
  const [count, setCount] = useState(0);

  return (
    <div className="app">
      <h1>Counter</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

During this execution:

1. `useState(0)` retrieves the initial state, which is `0`.
2. React prepares the `setCount` state update function.
3. The function returns JSX.
4. JSX is converted into React Element objects describing the `div`, `h1`, `p`, and `button`.

```js
{
  type: "div",
  props: {
    className: "app",
    children: [
      {
        type: "h1",
        props: {
          children: "Counter"
        }
      },
      {
        type: "p",
        props: {
          children: "Count: 0"
        }
      },
      {
        type: "button",
        props: {
          onClick: () => setCount(count + 1),
          children: "Increment"
        }
      }
    ]
  }
}
```

The `JSX compiler(Babel/React JSX transform)` transforms this `JSX into React Element objects` describing the UI

At this point, React has the description of what the UI should look like, but it hasn't created the actual DOM elements yet.

<br>
<br>

#### Stage 3: React reconciles the returned JSX and builds child Fibers

**1. React creates child Fibers**

React processes the returned `div` first and creates a Fiber for it.

Then it processes the children of the `div`:

- `h1` → creates a Fiber
- `p` → creates a Fiber
- `button` → creates a Fiber

The text inside elements, such as `"Counter"` and `"Count: 0"`, can also have their own HostText Fibers.

<br>

**2. The Fiber tree gets expanded**

Conceptually, the tree now looks like this:

```
HostRoot
   │
   ▼
App
   │
   ▼
div
   │
   ├── h1
   │    └── "Counter"
   │
   ├── p
   │    └── "Count: 0"
   │
   └── button
        └── "Increment"
```

React connects these Fibers using pointers:

- `child` → first child
- `sibling` → next sibling
- `return` → parent

For example, the `div` Fiber's `child` points to `h1`, `h1`'s `sibling` points to `p`, and `p`'s `sibling` points to `button`.

<br>

**3. What is happening at this stage?**

Because this is the first render:
- All these child Fibers are new.
- React identifies that these nodes need to be created in the DOM eventually.

This process is part of **reconciliation**.

<br>
<br>

#### Stage 4: React completes the Render Phase (Completion Work)

<br>

**1. React completes Fibers from the bottom upward**

```
          App
           │
           ▼
          div
           │
     ┌─────┼─────┐
     ▼     ▼     ▼
    h1     p   button
```

- React pehle `div` ka Fiber Node create karta hai, phir uske children (`h1`, `p`, `button`) ke Fiber Nodes create aur process karta hai.
- Jab children ka processing complete ho jaata hai, React wapas parent `div` Fiber par aata hai aur uska `completeWork` perform karta hai.
- `completeWork` ke dauran `React DOM elements` (jaise `div`, `h1`, `p`, `button`) ko prepare karta hai aur children ke prepared DOM nodes ko parent ke saath assemble karta hai.
- React ye bhi mark karta hai ki Commit Phase mein kya changes perform karne hain, jaise DOM nodes insert karna aur required properties/event handlers apply karna.
- **Fiber complete hone ka matlab:** Us Fiber ka Render Phase wala processing work finish ho gaya hai; iska matlab ye nahi ki DOM browser mein insert ho chuka hai. Actual DOM changes Commit Phase mein hote hain.

<br>

**2. React prepares DOM instances**

For the initial render, React DOM may create actual DOM objects during the Render Phase, such as:

```js
document.createElement("div");
document.createElement("h1");
document.createElement("p");
document.createElement("button");
```

But these are **not yet attached to the visible `#root` container**.

So there's an important distinction:

- DOM objects may already have been created.
- React is still in the Render Phase.
- The visible browser DOM has not yet been updated with this new UI.

<br>

**3. The Render Phase finishes**

Conceptually, the completed Fiber tree looks like this:

```
FiberRoot
   │
   ▼
HostRoot
   │
   ▼
App
   │
   ▼
div  ← DOM instance prepared
   │
   ├── h1  ← DOM instance prepared
   │    └── "Counter"
   │
   ├── p   ← DOM instance prepared
   │    └── "Count: 0"
   │
   └── button ← DOM instance prepared
        └── "Increment"
```

React has now finished determining what needs to be rendered and has prepared the necessary work.

<br>
<br>

#### Stage 5: Commit Phase — React updates the actual DOM

Now React enters the **Commit Phase**. Unlike the Render Phase, this phase applies the prepared changes to the actual browser DOM.

**1. React inserts DOM nodes into the root container**

Our HTML initially had an empty root:

```js
<div id="root"></div>
```

React now inserts the prepared DOM elements into this container.

Conceptually, the resulting DOM becomes:

```js
<div id="root">
  <div class="app">
    <h1>Counter</h1>
    <p>Count: 0</p>
    <button>Increment</button>
  </div>
</div>
```

React performs the necessary DOM operations to create the visible UI, set attributes and properties, and attach event handling.

<br>

**2. React completes the commit work**

During the Commit Phase, React also handles relevant commit-time work, such as layout effects and ref attachment, in the appropriate order.

After React's DOM updates and synchronous commit work, the browser can paint the updated UI to the screen.

<br>
<br>

### Current flow — Initial render complete

```
1. createRoot()
       ↓
2. root.render(<App />)
       ↓
3. Schedule update on HostRoot
       ↓
4. Render Phase
   ├── Process HostRoot
   ├── Create App Fiber
   ├── Execute App()
   ├── Reconcile returned JSX
   └── Build Fiber tree
       ↓
5. Commit Phase
   ├── Apply DOM mutations
   ├── Attach event handling
   ├── Handle refs and layout effects
   └── Complete commit work
       ↓
6. Browser paints UI
```

<br>
<br>

#### Stage 6: User clicks Increment — React schedules a state update

Now the user clicks the **Increment** button.

```js
() => setCount(count + 1)
```

it tells React that the component's state needs to be updated.

React creates an `internal update record` for the state change. Conceptually, it may look like:

```js
{
  action: 1,
  // Other internal scheduling information
}
```
The update is associated with the `useState` Hook belonging to the `App` Fiber.

```
App Fiber
   │
   └── useState Hook
         │
         ├── Current state: 0
         │
         └── Pending update: 1
```

React maintains this update information so it can process state updates in the appropriate order.

<br>

**3. React schedules work on the Fiber tree**

React now marks the relevant Fiber as having pending work and schedules the update on the root.

Conceptually:

```
FiberRoot
   │
   ▼
HostRoot
   │
   ▼
App Fiber  ← Pending state update
   │
   ▼
div
   ├── h1
   ├── p
   └── button
```

React uses its scheduling system (including **lanes**, which represent update priorities) to determine when this work should be processed.

Now React starts processing that scheduled update.

**1. React starts a new Render Phase**

- Instead of creating an entirely new Fiber tree from scratch, 
- React uses the `existing Fiber tree` and its `alternate mechanism` to `prepare` the `next version of the tree`. This next tree is called the **Work-in-Progress (WIP) Fiber tree**, where React processes the pending update.

<br>

**2. React processes the `useState` update queue**

React reaches the `App` Fiber and processes its Hook state update queue.

Previously:

```
count = 0;
```

The queued update was:

```
setCount(1);
```

React processes that update and calculates the new state:

```
count = 1;
```

This is the important point: **React calculates the updated state during the Render Phase, not by directly modifying the old state variable.**

<br>

**3. React executes `App()` again**

React re-renders the `App` component with the `updated state`.

```js
function App() {
  const [count, setCount] = useState(1); // New state during this render

  return (
    <div className="app">
      <h1>Counter</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

The new returned React Elements object now describe:

```js
div
 ├── h1 → "Counter"
 ├── p  → "Count: 1"   ← Changed
 └── button → "Increment"
```

<br>

### Where we are now

```
Click Increment
      ↓
setCount(1)
      ↓
Update queued & scheduled
      ↓
React starts Render Phase
      ↓
Processes useState update queue
      ↓
New state = 1
      ↓
App() executes again
      ↓
Returns new React Elements
      │
      ├── h1 → "Counter"       (unchanged)
      ├── p  → "Count: 1"      (changed)
      └── button → "Increment" (unchanged)
```
<br>
<br>

#### Stage 8: Reconciliation — React compares the old and new trees

In the previous stage, React executed `App` again and processed the Hook update queue.

The new state is:

```js
count = 1;
```

So `App` returned new JSX describing:

```js
<div className="app">
  <h1>Counter</h1>
  <p>Count: 1</p>
  <button onClick={() => setCount(count + 1)}>
    Increment
  </button>
</div>
```

Now React needs to determine **what actually changed compared to the previous render**.

**1. React compares the old and new React Elements**

Previous render:

```js
<p>Count: 0</p>
```

New render:

```js
<p>Count: 1</p>
```

React compares the corresponding elements using reconciliation rules, primarily their **type and key**.

| Old Element | New Element | Result            |
| ----------- | ----------- | ----------------- |
| `div`       | `div`       | Same type → reuse |
| `h1`        | `h1`        | Same type → reuse |
| `p`         | `p`         | Same type → reuse |
| `button`    | `button`    | Same type → reuse |

Because the element types remain the same, React can reuse the existing Fiber nodes rather than replacing the entire subtree.

<br>

**2. React identifies the actual change**

Although React re-renders `App` and receives new JSX, the only meaningful change in our example is:

```
- Count: 0
+ Count: 1
```

Conceptually, React identifies the `p` element's text content as needing an update.

```
Old Fiber Tree                 New/WIP Fiber Tree

App                            App
 │                              │
 ▼                              ▼
div                            div   (reuse)
 │                              │
 ├── h1                         ├── h1  (unchanged)
 ├── p                          ├── p   (text changed)
 │   └── "Count: 0"              │   └── "Count: 1"
 └── button                     └── button (unchanged)
```

React does not need to recreate the `div`, `h1`, `p`, or `button` DOM elements merely because the count changed.

<br>

**3. React marks the required update**

During reconciliation, React records the work that needs to happen during the Commit Phase.

Conceptually:

```
p Fiber
   │
   └── Update flag
         │
         └── Update text content from "Count: 0"
             to "Count: 1"
```

This is a simplified explanation of the work React tracks internally using Fiber flags.

<br>
<br>

#### Stage 9: Commit Phase — React updates only the changed DOM

Now React enters the **Commit Phase** to apply this change to the actual browser DOM.

**1. React uses the work identified during reconciliation**

React already knows:

- The `div` is the same element.
- The `h1` is unchanged.
- The `p` contains changed text.
- The `button` is unchanged.

Therefore, React doesn't need to recreate the entire UI.

<br>

**2. React updates the DOM**

The previous DOM was:

```js
<p>Count: 0</p>
```

React performs the necessary DOM mutation to update it:

```js
<p>Count: 1</p>
```

The rest of the DOM remains intact:

<br>

**3. Browser displays the updated UI**

After React commits the DOM changes, the browser can paint the updated screen.

<br>
<br>

### **Entire update flow we have learned**

```
User clicks Increment
        ↓
setCount(1)
        ↓
React schedules update
        ↓
Render Phase
        ↓
App executes again
        ↓
Hook queue → new state = 1
        ↓
New React Elements are created
        ↓
Reconciliation compares old and new
        ↓
Identifies text change in <p>
        ↓
Commit Phase
        ↓
DOM text changes: 0 → 1
        ↓
Browser paints updated UI
```


bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb



# **Topic 2 — React Fiber: Why React can interrupt rendering**

So far, we learned how React performs rendering and reconciliation. Now let's understand **why React introduced Fiber architecture**.

## **Stage 1: The problem with the old rendering approach**

Imagine you have a React application with 5,000 components.

When a state update happens, React needs to:

1. Execute components.
2. Compare old and new React Elements.
3. Perform reconciliation.
4. Determine the required DOM changes.

In the older React architecture (before Fiber), rendering was largely synchronous and recursive. Once React started processing a large rendering task, it couldn't easily pause that work and give control back to the browser.

### **Imagine this situation**

The user types in a search input:

```
User types "R"
       ↓
React starts rendering 5,000 components
       ↓
Rendering takes 200ms
       ↓
User tries to type "E"
       ↓
Browser is busy
       ↓
Input feels laggy
```

JavaScript executes on the main thread, so if React occupies it with long-running rendering work, the browser may not get an opportunity to process input or paint smoothly.

## **Main thread — blocking example**

React rendering (200ms)

Browser cannot process other main-thread work during this blocking task.

Illustrative timeline, not a measured React workload.

This could cause:

- Laggy input
- Frozen UI
- Delayed animations
- Poor user experience

## **Why Fiber was introduced**

React Fiber redesigned the reconciliation architecture so React can divide rendering work into smaller units.

Instead of treating the entire rendering process as one large task, React can work on individual Fibers.

Conceptually:

```
Old approach:

Render everything ──────────────────────► Finish


Fiber approach:

Work 1 ──► Work 2 ──► Pause
                         │
                    Browser gets time
                         │
                  Resume Work 3 ──► Work 4
```

Fiber gives React the ability to:

- Pause rendering work.
- Resume rendering later.
- Prioritize more important updates.
- Abandon outdated rendering work.
- Schedule work according to priority.

**Important:** This interruptibility applies to the Render Phase, not the Commit Phase. React needs to commit a completed tree synchronously so the DOM doesn't end up partially updated.

We'll stop here.

**Next stage:** How a Fiber node represents an individual unit of work and how React traverses the Fiber tree to make rendering interruptible.



## **Topic 2 — Stage 2: Fiber Node as a Unit of Work**

In the previous stage, we learned that Fiber allows React to break rendering into smaller pieces of work so it can pause, resume, or prioritize rendering.

Now let's understand **what exactly is one unit of work**.

### **1. Every component/element gets a Fiber node**

Consider our Counter:

```
function App() {
  const [count, setCount] = useState(0);

  return (
    <div className="app">
      <h1>Counter</h1>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

React creates a Fiber tree conceptually like this:

```
App Fiber
   │
   ▼
div Fiber
   │
   ├── h1 Fiber
   │     └── Text Fiber
   │
   ├── p Fiber
   │     └── Text Fiber
   │
   └── button Fiber
         └── Text Fiber
```

Each Fiber node represents work React needs to perform or track for that particular component or element.

For example:

- `App` Fiber → execute the function component and process Hooks.
- `div` Fiber → handle the host DOM element.
- `p` Fiber → handle the paragraph and its children.
- Text Fiber → handle text content.

### **2. Fiber nodes contain traversal pointers**

Fiber nodes are linked together using three important pointers:

| Pointer   | Purpose                          |
| --------- | -------------------------------- |
| `child`   | Points to the first child Fiber  |
| `sibling` | Points to the next sibling Fiber |
| `return`  | Points back to the parent Fiber  |

For example:

```
                 App
                  │
                child
                  ▼
                 div
                  │
                child
                  ▼
                 h1 ──sibling──► p ──sibling──► button
                  ▲                ▲                 ▲
                  └──── return ────┴──── return ────┘
```

These pointers allow React to traverse the tree without relying solely on recursive function calls.

### **3. Why this makes rendering interruptible**

React can process one Fiber, move to the next Fiber, and check whether it should continue or yield control.

Conceptually:

```
Process App Fiber
       ↓
Process div Fiber
       ↓
Process h1 Fiber
       ↓
Should React continue?
       │
       ├── Yes → Process next Fiber
       │
       └── No  → Pause and yield
                    ↓
              Resume later
```

The Fiber node is therefore a unit of work React can process individually.

Interview takeaway: Fiber is not just a tree representing the UI. It is also a data structure that represents units of work, with pointers that allow React to traverse, schedule, pause, resume, and prioritize rendering.

We'll stop here.

Next stage: **How React actually traverses the Fiber tree using&#x20;**`child`**,&#x20;**`sibling`**, and&#x20;**`return`**&#x20;pointers (the&#x20;**`beginWork`**&#x20;and&#x20;**`completeWork`**&#x20;flow).**



## **Topic 2 — Stage 3: How React traverses the Fiber Tree**

In the previous stage, we learned that Fiber nodes have three important pointers:

- `child`
- `sibling`
- `return`

Now let's see how React actually uses these pointers to traverse the Fiber tree.

React's traversal has two major parts:

1. **Begin Work** — process a Fiber and move down toward its children.
2. **Complete Work** — once children are processed, complete the current Fiber and move back up.

### **1. Begin Work — moving downward**

React starts with the `App` Fiber.

It processes the current Fiber and checks whether it has a child.

If it has a child, React moves to that child.

For our example:

```
App
 └── div
      ├── h1
      ├── p
      └── button
```

The traversal begins like this:

```
App
 ↓
div
 ↓
h1
 ↓
Text: Counter
```

Conceptually, React performs `beginWork` on each Fiber to determine what work is required and which child Fiber should be processed next.

### **2. Complete Work — moving upward**

Suppose React reaches the text node `"Counter"` and there are no more children to process.

Now React cannot move further down, so it starts completing the work and moves back to its parent.

```
App
 └── div
      ├── h1
      │    └── Counter  ← reached the bottom
      │         ↑
      │       Complete
      │         ↑
      │        h1
      ├── p
      └── button
```

During completion, React finishes the current Fiber and checks whether it has another sibling to process.

### **3. React moves to siblings**

After completing `h1`, React sees that `h1` has a sibling `p`.

So instead of going back to `App` immediately, it moves to `p`.

```
div
 ├── h1  ✓ Completed
 ├── p   ← Next
 └── button
```

After finishing `p`, it moves to `button`.

Once all children are completed, React moves back to the parent `div`, then eventually to `App`.

### **4. The complete traversal pattern**

## **Fiber traversal**

**App**

beginWork ↓

**div**

beginWork ↓

**h1**

Complete ↑

**p**

Complete ↑

**button**

Complete ↑

Children processed through siblings →

Complete Work ↑

Simplified traversal sequence:

```
App          → beginWork
  div        → beginWork
    h1       → beginWork
      Text   → beginWork
      Text   → completeWork
    h1       → completeWork
    p        → beginWork
      Text   → beginWork
      Text   → completeWork
    p        → completeWork
    button   → beginWork
      Text   → beginWork
      Text   → completeWork
    button   → completeWork
  div        → completeWork
App          → completeWork
```

### **The important concept**

React uses this traversal pattern:

```
Go DOWN  → beginWork
Go DOWN  → beginWork
No child → completeWork
Go UP    → completeWork
Sibling  → beginWork
```

This traversal allows React to process the Fiber tree in small units instead of doing the entire rendering task as one uninterrupted recursive operation.

**Next stage:** We'll connect this traversal with scheduling—how React decides whether to continue processing Fibers, pause, yield to the browser, or resume later.


## **Topic 2 — Stage 4: How React decides to continue, pause, or yield**

In the previous stage, we learned how React traverses Fibers using `beginWork` and `completeWork`.

Now the important question is:

**After processing some Fibers, how does React decide whether to continue rendering or give control back to the browser?**

This is where the **Scheduler and time slicing** come into play.

### **1. React processes Fiber work**

Suppose we have a large component tree:

```
App
 └── Dashboard
      ├── Header
      ├── Sidebar
      ├── Charts
      ├── Reports
      └── Transactions
```

React starts processing Fibers:

```
App         ✓
Dashboard   ✓
Header      ✓
Sidebar     ✓
Charts      ← Currently processing
```

React doesn't necessarily need to finish the entire tree in one go.

### **2. React checks whether it should continue**

Conceptually, React's work loop does something similar to:

```
while (nextUnitOfWork !== null) {
  performUnitOfWork(nextUnitOfWork);

  if (shouldYield()) {
    break;
  }
}
```

This is **simplified pseudocode**, not the exact React implementation.

- `performUnitOfWork()` processes one Fiber.
- `shouldYield()` checks whether React should stop doing rendering work for now.

If React should continue, it processes the next Fiber.

If React should yield, it stops its current render work and allows the browser to handle other tasks.

### **3. What happens when React yields?**

Imagine rendering a large dashboard.

## **Conceptual time-sliced rendering**

Slice 1 — React rendering

App

Header

Sidebar

Charts

Yield — browser gets a chance

Input

Paint

Events

Slice 2 — React resumes

Reports

Transactions

Finish

React may pause its render work, allow other main-thread work to run, and resume later.

This helps improve responsiveness.

### **4. Important clarification**

Not every React render is interruptible in practice.

- Concurrent rendering allows React to interrupt, restart, or abandon render work when appropriate.
- React may render synchronously depending on the update and execution mode.
- Individual JavaScript functions/components aren't magically interrupted in the middle of execution.
- The Commit Phase is not time-sliced like the Render Phase; DOM mutations are committed synchronously.

For example, if one component contains a huge synchronous loop, React cannot pause in the middle of that loop just because it uses Fiber.

### **Interview takeaway**

> React Fiber represents rendering as units of work. Its Scheduler and work loop allow React to process these units, check whether it should yield, and pause or resume render work to maintain UI responsiveness. This capability is primarily associated with concurrent rendering.

We'll stop here.

**Next stage:** How React prioritizes updates using **Lanes**, for example prioritizing user typing over a slow dashboard update.


# **Topic 2 — Stage 5: React Lanes — Update Prioritization**

In the previous stage, we learned that React can pause rendering, yield to the browser, and resume work later.

Now the question is:

**If multiple updates happen at the same time, which one should React process first?**

This is where **Lanes** come in.

## **1. Imagine this real-world scenario**

Suppose you have a dashboard with:

- A search input
- A large table with 5,000 records
- Filtering logic that takes time to render

When a user types in the search box, two updates happen:

```
User types "R"
       │
       ├── Update search input value
       │
       └── Update/filter 5,000 records
```

Both updates are related, but they don't have equal importance.

The search input should respond immediately. The large table can update slightly later.

## **2. React assigns different priorities (Lanes)**

React internally uses a system called **Lanes** to represent update priority.

Conceptually:

| Update                      | Priority        |
| --------------------------- | --------------- |
| Typing / urgent interaction | High priority   |
| Normal UI updates           | Normal priority |
| Transition updates          | Lower priority  |

For example:

```
import { useState, useTransition } from "react";

function Search() {
  const [search, setSearch] = useState("");
  const [filteredData, setFilteredData] = useState([]);
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    const value = e.target.value;

    // Urgent update
    setSearch(value);

    // Non-urgent update
    startTransition(() => {
      setFilteredData(filterLargeDataset(value));
    });
  }

  return (
    <>
      <input value={search} onChange={handleChange} />

      {isPending && <p>Updating results...</p>}

      <Results data={filteredData} />
    </>
  );
}
```

### **What's happening here?**

**Urgent update:**

```
setSearch(value);
```

React prioritizes updating the input so the user sees the typed character immediately.

**Non-urgent update:**

```
startTransition(() => {
  setFilteredData(filterLargeDataset(value));
});
```

React marks the update as a Transition. This allows React to prioritize more urgent work, such as additional typing, over rendering the large results UI.

## **3. How React handles competing updates**

Imagine the user types `R`, then quickly types `E`.

```
Update 1: Search = "R"
Update 2: Search = "RE"
```

React may start rendering results for `"R"`.

But before it finishes, a newer urgent update arrives for `"RE"`.

Conceptually:

```
Render results for "R"
          │
          ▼
New urgent update: "RE"
          │
          ▼
React can interrupt outdated rendering
          │
          ▼
Prioritize "RE"
          │
          ▼
Render latest results
```

React may interrupt, restart, or abandon the in-progress render and prioritize newer work. This avoids wasting time completing outdated UI work when a more important update has arrived.

## **4. How Lanes work internally — simplified**

Internally, React represents lanes using bitmasks rather than a simple numeric priority list.

Conceptually:

```
Pending updates on FiberRoot

┌────────────────────────────┐
│ Urgent lane               │ ← Process first
│ Transition lane           │ ← Process later
│ Other pending lanes       │
└────────────────────────────┘
```

React tracks pending lanes on the root and selects which lanes to process based on scheduling rules, priority, and other conditions.

### **Interview takeaway**

> React Lanes are an internal priority mechanism that allows React to track and prioritize different updates. With concurrent rendering and transitions, React can prioritize urgent updates, interrupt lower-priority render work, and keep the UI responsive.

We'll stop here.

**Next stage:** How React handles interrupted rendering, abandons outdated Work-in-Progress trees, and starts rendering newer updates.


# **Topic 2 — Stage 6: Interrupting and Abandoning Work-in-Progress**

In the previous stage, we learned how React uses **Lanes** to prioritize updates.

Now let's understand what happens when React is already rendering something, but a more important update arrives.

## **1. React starts rendering an update**

Imagine a search page with a large list.

The user types `A`, and React starts rendering the filtered results for `A`.

```
Current UI:
Search = ""
Results = all records

New update:
Search = "A"
```

React starts building the new Work-in-Progress (WIP) tree.

```
Current Fiber Tree (committed)
          │
          │ remains intact
          ▼
Work-in-Progress Tree
          │
          ├── App              ✓
          ├── Search           ✓
          ├── Results         ← rendering
          └── List            ← pending
```

The Current tree is still the tree representing the UI currently committed to the DOM.

## **2. A newer update arrives**

Before React finishes rendering results for `A`, the user types another character: `B`.

Now the latest search value is `AB`.

```
Update 1 → Search = "A"   (Transition)
Update 2 → Search = "AB"  (Urgent input)
```

React recognizes that the newer urgent update should be prioritized.

## **3. React interrupts the old render**

React can stop processing the current render work for `A` and switch to processing the urgent update.

```
Rendering results for "A"
             │
             ▼
       New update "AB"
             │
             ▼
       React interrupts
             │
             ▼
       Prioritizes "AB"
```

The old WIP render hasn't been committed, so the browser DOM still shows the previous committed UI.

React doesn't show a half-rendered tree.

## **4. What happens to the old WIP tree?**

React may reuse some existing work or discard/restart the interrupted work, depending on the scheduling situation and whether the work remains useful.

Conceptually:

```
Current Tree (committed)
        │
        ├── Previous UI → remains available
        │
        ▼
WIP Tree for "A"
        │
        └── Interrupted / potentially discarded
                    │
                    ▼
            WIP work for "AB"
                    │
                    ▼
              Render completes
                    │
                    ▼
                 Commit
```

The key distinction:

- **Current tree:** represents the committed UI.
- **WIP tree:** React's attempt to prepare the next UI.
- **Interrupted render:** hasn't been committed.
- **Commit:** applies the completed update to the DOM.

## **5. Why this is important**

This is one of the major benefits of Fiber architecture and concurrent rendering.

React can avoid committing an outdated result when a more relevant update arrives, helping keep interactions responsive.

### **Interview answer**

> In concurrent rendering, React can interrupt an ongoing render when a higher-priority update arrives. The Current Fiber tree remains the committed version, while the Work-in-Progress tree contains the new rendering attempt. React can reuse or abandon that work and prioritize the newer update. Since the interrupted render hasn't been committed, the DOM remains consistent.

We've now covered:

- Fiber architecture
- Units of work
- `beginWork` and `completeWork`
- Scheduling and yielding
- Lanes and priorities
- Interrupting and restarting render work

**Next topic:** We can go deeper into **Current Fiber vs Work-in-Progress Fiber and the double-buffering mechanism**—how React keeps two Fiber trees and switches between them after a successful commit.

bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb


<br>
<br>

> ### Type of component in react

1. Functional Components and Class Components

<details>

```js
// Functional component
function Welcome() {
  return <h1>Hello, React!</h1>;
}

export default Welcome;
```

```js
// Class component
import React from "react";

class Counter extends React.Component {
  constructor(props) {
    super(props);

    this.state = {
      count: 0,
    };
  }

  render() {
    return (
      <div>
        <h2>{this.state.count}</h2>

        <button
          onClick={() =>
            this.setState({ count: this.state.count + 1 })
          }
        >
          Increment
        </button>
      </div>
    );
  }
}
```
</details>

2. Stateless and Stateful Components

<details>

```js
// Stateless component
function UserProfile({ name }) {
  return <h2>Welcome, {name}</h2>;
}
```

```js
import { useState } from "react";

function UserProfile() {
  const [name, setName] = useState("Pradeep");

  return (
    <div>
      <h2>{name}</h2>
      <button onClick={() => setName("Rahul")}>
        Change Name
      </button>
    </div>
  );
}
```
</details>

3. Controlled and Uncontrolled Components

```js
// Controlled component

import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");

  return (
    <input
      value={email}
      onChange={(e) => setEmail(e.target.value)}
      placeholder="Enter email"
    />
  );
}
```

```js
// Uncontrolled component

import { useRef } from "react";

function LoginForm() {
  const emailRef = useRef(null);

  function handleSubmit() {
    console.log(emailRef.current.value);
  }

  return (
    <>
      <input ref={emailRef} placeholder="Enter email" />

      <button onClick={handleSubmit}>
        Submit
      </button>
    </>
  );
}
```

<br>
<br>

> ### Types of errors in React

| Error type               | What it means  (Solution)                             | Example                                                     |
| ------------------------ | ------------------------------------------- | ----------------------------------------------------------- |
| **Render errors**        | Error while rendering a component  (Error Boundary)         | Accessing `user.name` when `user` is `undefined`            |
| **Event handler errors** | Error inside an event callback   (try-catch)           | Error while submitting a form or clicking a button          |
| **Async errors**         | Error from API calls, promises, async/await (try-catch) | API returns 500 or network failure                          |
| **Runtime errors**       | JavaScript error during execution  (defensive coding ie handling through optional ?)         | `Cannot read properties of undefined`                       |
| **Build/compile errors** | Error during compilation or development     | Syntax error, invalid JSX, TypeScript error                 |
| **Logic errors**         | Code runs but produces incorrect behavior   | Wrong calculation, incorrect condition, faulty state update |


<br>
<br>

> ### how using useref makes it to call the uncontrolled component

We need to distinguish between React controlling the **DOM element's value** and React providing a **reference to the DOM element**.

### **1. What does&#x20;**`useRef`**&#x20;actually do here?**

```js
const emailRef = useRef(null);

<input ref={emailRef} />
```

`useRef` creates a reference object:

```js
{
  current: null
}
```

After React mounts the input, React assigns the actual DOM element to `emailRef.current`.

Conceptually:

```js
emailRef.current = HTMLInputElement;
```

Now we can access the DOM element directly:

```js
emailRef.current.value;
```

But notice, **we are not telling React what the input's value should be.** We are just accessing the DOM element.

<br>

#### 2. Who controls the value?

In this example:

```js
<input ref={emailRef} />
```

When the user types:

```
P → Pr → Pra → Prad → Pradeep
```

The `browser itself updates the input's value internally`.

React is not updating state after every keystroke. We are only reading the value when we need it.

```js
function handleSubmit() {
  console.log(emailRef.current.value);
}
```

Here, we are reading the DOM value, not reading a React state variable.

<br>

#### 3. Compare&#x20;**`useRef`**&#x20;vs&#x20;`useState`

**Uncontrolled — useRef**
- Browser / DOM owns the input value
- React ref provides access to the DOM
- Read the value when required

**Controlled — useState**
- React state owns the input value
- `onChange` updates React state
- React renders the input using the updated state

<br>
<br>

> ### Second argument of React.memo 

The second argument of React.memo is a custom comparison function called arePropsEqual. It receives the previous and next props and returns a boolean. 

If it returns true, React skips the re-render because it considers the props unchanged; if it returns false, React re-renders the component.

We use it when the default shallow comparison is not sufficient, such as with complex props or performance-sensitive components. However, we need to compare all props that affect the rendered output, otherwise we may cause stale UI.

```js
const TableRow = React.memo(
  function TableRow({ user, selected, onSelect }) {
    return (
      <tr>
        <td>{user.name}</td>
        <td>{user.email}</td>
        <td>{selected ? "Selected" : "Not selected"}</td>
      </tr>
    );
  },
  (prevProps, nextProps) => {
    return (
      prevProps.user.id === nextProps.user.id &&
      prevProps.selected === nextProps.selected
    );
  }
);
```

<br>
<br>

> ### Suppose we have the login form, we have parent component in which we have child component of input and button, how you will avoid the rerendering in parent component

- Solution 1: React.memo()
- Solution 2: Use uncontrolled components with refs
- Use a state management library

```js
function Login() {
  const emailRef = useRef(null);
  const passwordRef = useRef(null);

  const handleSubmit = (e) => {
    e.preventDefault();

    console.log(emailRef.current.value);
    console.log(passwordRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={emailRef} placeholder="Email" />

      <input
        ref={passwordRef}
        type="password"
        placeholder="Password"
      />

      <button type="submit">Login</button>
    </form>
  );
}
```

<br>

### Since you mentioned of using the useref, what are the limitations of useRef

**Note**: Keep in mind when we use the ref as normal then we get ref.current, but when we are using the input then it will be ref.current.value

**1. Updating ref doesn't trigger re-render**

<details>

```js
const countRef = useRef(0);

const increment = () => {
  countRef.current++;
  console.log(countRef.current);
};
```

React won't re-render the component when `current` changes. Therefore, you cannot rely on it to update the UI.

</details>

**2. UI doesn't automatically stay synchronized**

<details>

If you store an input value in a ref, React doesn't know when it changes.

For example, if you want to show live validation messages while the user types, `useRef` alone isn't sufficient. You need state or another subscription mechanism.

</details>

**3. No automatic previoud change tracking**

<details>

Unlike `useState`, refs don't provide a previous-versus-current value update mechanism or trigger effects when `.current` changes.

#### We can do the previous manually but useState provide automatically basically updating a value and React tracking that update are two different things.
```js
function Counter() {
  const countRef = useRef(0);

  const handleClick = () => {
    const previousValue = countRef.current;

    countRef.current = countRef.current + 1;

    const currentValue = countRef.current;

    console.log("Previous:", previousValue);
    console.log("Current:", currentValue);
  };

  return (
    <button onClick={handleClick}>
      Increment
    </button>
  );
}
```

```js
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("Count changed:", count);
  }, [count]);

  return (
    <button onClick={() => setCount(prev => prev + 1)}>
      Increment
    </button>
  );
}
```

</details>

**4. Ref values are not reactive dependencies**

<details>

Below code won't work
```js
useEffect(() => {
  console.log(countRef.current);
}, [countRef.current]);
```

This is not a reliable way to detect ref changes. Updating `.current` doesn't trigger a render, so React may not re-evaluate the dependency.

</details>

**5. Not suitable for complex form validation**

<details>

For forms requiring:

- Real-time validation
- Conditional fields
- Dynamic error messages
- Dependent field values
- Live character counts

Using refs alone can make the implementation difficult to maintain.

</details>

#### **useRef vs useState**

| Feature                      | useRef    | useState            |
| ---------------------------- | --------- | ------------------- |
| Triggers re-render           | No        | Yes                 |
| Stores mutable value         | Yes       | Yes, through setter |
| Updates UI automatically     | No        | Yes                 |
| DOM access                   | Yes       | Not directly        |
| Previous value storage       | Yes       | Possible            |
| Suitable for live validation | Not alone | Yes                 |

<br>

> ### Notes of react
we need to create the .config file of main react component, which contains mainly that content constants, functions not the hooks, or the some constant return the smaller content

<br>

> ### Interview Pratice code

1. Call api https://dummyjson.com/products, show data in table and make input which filters the data

<details>

```js
import React, { useEffect, useState } from "react";

export default function ProductTable() {
  const [products, setProducts] = useState([]);
  const [search, setSearch] = useState("");

  useEffect(() => {
    fetch("https://dummyjson.com/products")
      .then((res) => res.json())
      .then((data) => setProducts(data.products));
  }, []);

  const filteredProducts = products.filter((product) =>
    product.title.toLowerCase().includes(search.toLowerCase()) ||
    product.description.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div>
      <h2>Product List</h2>

      <input
        type="text"
        placeholder="Search products..."
        value={search}
        onChange={(e) => setSearch(e.target.value)}
      />

      <table border="1" cellPadding="10">
        <thead>
          <tr>
            <th>Title</th>
            <th>Description</th>
            <th>Price</th>
          </tr>
        </thead>

        <tbody>
          {filteredProducts.map((product) => (
            <tr key={product.id}>
              <td>{product.title}</td>
              <td>{product.description}</td>
              <td>${product.price}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```
</details>

2. Take some array of object, make filter from it

<details>

```js
import React, { useState } from "react";

function App() {
  const [user, setUser] = useState([
    { id: 1, name: "Amit Sharma" },
    { id: 2, name: "Priya Singh" },
    { id: 3, name: "Rahul Kumar" },
    { id: 4, name: "Neha Verma" },
  ]);

  const [search, setSearch] = useState("");

  const filteredUsers = user.filter((el) =>
    el.name.toLowerCase().includes(search.trim().toLowerCase())
  );

  return (
    <div>
      <h2>Name List</h2>

      <input
        type="text"
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        placeholder="Search name"
      />

      <div>
        {filteredUsers.map((el) => (
          <h2 key={el.id}>{el.name}</h2>
        ))}
      </div>
    </div>
  );
}

export default App;
```
</details>


3. Custom hook for the debounce

<details>

```jsx
import { useState, useEffect } from "react";

function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(timer); // cleanup on value change
    };
  }, [value, delay]);

  return debouncedValue;
}

export default useDebounce;
```


```jsx
import React, { useState } from "react";
import useDebounce from "./useDebounce";

function SearchComponent() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 500);


  // if api call needed
  useEffect(() => {
    if (debouncedQuery) {
      fetchData(debouncedQuery); // API call, set some value in usestate and render the data
    }
  }, [debouncedQuery]);

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <p>Debounced: {debouncedQuery}</p>
    </div>
  );
}
```
</details>

<br>

4. Custom fetch hook

<details>

```jsx
import { useState, useEffect } from "react";

export default function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!url) return;

    const fetchData = async () => {
      try {
        setLoading(true);
        setError(null);

        const res = await fetch(url);

        if (!res.ok) {
          throw new Error("Something went wrong");
        }

        const result = await res.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}
```


```jsx
import React from "react";
import useFetch from "./useFetch";

export default function App() {
  const { data, loading, error } = useFetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <ul>
      {data?.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}
```
</details>

<br>

> ### What is `server.proxy` in Vite?

<details>

In Vite, `server.proxy` is a configuration option that allows your frontend development server to forward API requests to another server (usually your backend).

It is mainly used to:

1. Avoid CORS issues during local development.
2. Connect your React/Vue frontend to a backend API.
3. Avoid hardcoding backend URLs in frontend API calls.
4. Make frontend requests appear to come from the same origin during development.

#### 1. Example without proxy

Suppose you have two applications running:

| Application           | URL                     |
| --------------------- | ----------------------- |
| React frontend (Vite) | `http://localhost:5173` |
| Node.js backend       | `http://localhost:3000` |

Your frontend makes an API request:

```
fetch("http://localhost:3000/api/users");
```

Because the frontend and backend have different origins (different ports), the browser applies CORS restrictions.

Your backend must allow the frontend origin, otherwise the browser can block access to the response.

<br>

#### 2. Example with Vite proxy

Configure the proxy in `vite.config.js`:

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      "/api": {
        target: "http://localhost:3000",
        changeOrigin: true,
      },
    },
  },
});
```

Now, in your React application:

```
fetch("/api/users");
```

Vite automatically forwards the request to your backend.

The browser talks to Vite, and Vite forwards the API request to Node.js.


### 3. Understanding the proxy options

| Option               | Purpose                                                          |
| -------------------- | ---------------------------------------------------------------- |
| `"/api"`             | Matches requests beginning with `/api`                           |
| `target`             | Backend server where requests are forwarded                      |
| `changeOrigin: true` | Changes the outgoing request's `Host` header to match the target |
| `rewrite`            | Modifies the request path before forwarding                      |
| `ws: true`           | Enables WebSocket proxying                                       |

For example, suppose your backend endpoint is `/users`, not `/api/users`.

You can remove `/api` before forwarding:

```js
proxy: {
  "/api": {
    target: "http://localhost:3000",
    changeOrigin: true,
    rewrite: (path) => path.replace(/^\/api/, ""),
  },
}
```

Now:

```
Frontend: http://localhost:5173/api/users
Backend:  http://localhost:3000/users
```

#### 4. Does Vite proxy work in production?

No, `server.proxy` is a development server feature.

When you build your application using:

```
npm run build
```

Vite generates static production assets. Its development proxy is not included.

In production, you typically configure a reverse proxy such as Nginx, use a backend gateway, or configure CORS on your backend.

</details>

<br>

> ### Lifecycle method of react

React lifecycle methods are methods that get called at different stages of a component's lifecycle.

There are **3 main phases** in the React component lifecycle:
1. Mounting
2. Updating
3. Unmounting

<br>
<br>

> ### Other than useeffect, is there any other lifecycle method
The three Hooks to remember are:
1. useEffect() – Runs after the component commits and generally after the browser paints. it occurs after commit phase
2. useLayoutEffect() – Runs after DOM mutations but before browser paint. It occurs in commit phase
3. useInsertionEffect() – Runs before layout effects, primarily for dynamic CSS injection.

<br>

#### useInsertionEffect in React

`useInsertionEffect` is a React Hook primarily designed for **CSS-in-JS libraries** to insert styles into the DOM before the browser paints and before `useLayoutEffect` runs.

It helps prevent situations where styles are inserted too late, potentially causing layout flickering or incorrect visual rendering.

```js
import { useInsertionEffect } from "react";

function Button() {
  useInsertionEffect(() => {
    const style = document.createElement("style");

    style.textContent = `
      .my-button {
        color: red;
        background: yellow;
      }
    `;

    document.head.appendChild(style);

    return () => {
      style.remove();
    };
  }, []);

  return <button className="my-button">Click Me</button>;
}
```

<br>

**Difference between React effects**

| Hook                 | Execution timing                          | Primary use                            |
| -------------------- | ----------------------------------------- | -------------------------------------- |
| `useEffect`          | After browser paint (generally)           | API calls, subscriptions, side effects |
| `useLayoutEffect`    | After DOM mutations, before browser paint | DOM measurement, layout adjustments    |
| `useInsertionEffect` | Before layout effects                     | Injecting CSS styles                   |

```
React Render
     |
     v
DOM Mutations
     |
     v
useInsertionEffect
     |
     v
useLayoutEffect
     |
     v
Browser Paint
     |
     v
useEffect
```

#### Important interview points

- It is mainly used by **CSS-in-JS libraries** such as styled-components or Emotion.
- It executes before `useLayoutEffect`.
- It helps style libraries inject CSS before layout effects perform measurements.
- It cannot be used to update React state.
- Refs are not available yet during `useInsertionEffect`.
- For normal application code, prefer `useEffect` or `useLayoutEffect`.

<br>
<br>

> ### Automatic Batching in Modern React (React 18+)

**Automatic batching** is a performance optimization where React groups multiple state updates together and performs **a single re-render instead of re-rendering after every state update**.

It was introduced in **React 18** and works with the modern root API (`createRoot`).&#x20;


**How it works internally**

When you call a state setter:

1. React **queues** the state update.
2. It doesn't immediately render after each setter.
3. React schedules the work to be processed.
4. More updates happening within the same batch are added to the queue.
5. React processes the queued updates together.
6. It renders the component once with the updated state and commits the changes to the DOM.

```js
setCount(count + 1);
setIsVisible(true);
setTheme("dark");
```

The important thing: **batching doesn't mean React combines the setter calls into one setter.** It queues individual updates and processes them together.


**Can we disable automatic batching?**

Yes. In rare cases when you need React to update the DOM immediately, you can use `flushSync`.

```js
import { flushSync } from "react-dom";

flushSync(() => {
  setCount(c => c + 1);
});

// DOM is updated synchronously here
```

But `flushSync` should be used sparingly because it forces React to flush work synchronously and can reduce performance.

<br>
<br>

> ### How will you create error boundaries in functional component

In React, **we cannot directly implement an Error Boundary using a functional component alone**, because React's Error Boundary lifecycle methods are available only in class components (React 18 and earlier).

However, we can use a small class component as an Error Boundary and wrap our functional components inside it.

### 1. Implementation using class component

```js
import React from "react";

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false
    };
  }

  static getDerivedStateFromError(error) {
    // Update state to show fallback UI
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // Log error to monitoring service
    console.error("Error caught:", error);
    console.error("Error Info:", errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong!</h2>;
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

**Using it with functional components**
```js
function UserProfile() {
  const user = null;

  // This will throw an error during rendering
  return <h1>{user.name}</h1>;
}

function App() {
  return (
    <ErrorBoundary>
      <UserProfile />
    </ErrorBoundary>
  );
}

export default App;
```

When `UserProfile` throws an error during rendering:

1. `getDerivedStateFromError()` updates the boundary state.
2. `componentDidCatch()` receives the error and component stack.
3. React renders the fallback UI.
4. The rest of the application outside that boundary can continue working.

<br>

### 2. Using the external package

You can use third-party libraries such as `react-error-boundary`, which provide a functional API.

Example:

```js
import { ErrorBoundary } from "react-error-boundary";

function Fallback({ error, resetErrorBoundary }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>

      <button onClick={resetErrorBoundary}>
        Try Again
      </button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary FallbackComponent={Fallback}>
      <UserProfile />
    </ErrorBoundary>
  );
}
```

<br>

**2. Important: What errors can Error Boundaries catch?**

| Error type                           | Caught by Error Boundary? |
| ------------------------------------ | ------------------------- |
| Rendering errors                     | Yes                       |
| Errors in child lifecycle processing | Yes                       |
| Errors in event handlers             | No                        |
| Errors inside `setTimeout()`         | No                        |
| Errors in Promise callbacks          | No                        |
| Errors inside Error Boundary itself  | No                        |

For event handlers and asynchronous operations, use `try...catch` and handle the error explicitly.

**Rendering errors**

```js
function UserProfile() {
  const user = null;

  return <h1>{user.name}</h1>; // TypeError
}

function App() {
  return (
    <ErrorBoundary>
      <UserProfile />
    </ErrorBoundary>
  );
}
```

**Child component errors**

```js
function UserDetails({ user }) {
  return (
    <div>
      <h2>{user.address.city}</h2>
    </div>
  );
}

function UserProfile() {
  // Imagine this data came from an API
  const user = {
    name: "John",
    address: null
  };

  return (
    <div>
      <h1>{user.name}</h1>
      <UserDetails user={user} />
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary>
      <UserProfile />
    </ErrorBoundary>
  );
}
```

**Errors in hooks during rendering**

```js
function useUserConfig(config) {
  const theme = config.theme;

  return theme.toUpperCase();
}

function UserProfile() {
  const config = null;

  const theme = useUserConfig(config);

  return <h1>{theme}</h1>;
}

function App() {
  return (
    <ErrorBoundary>
      <UserProfile />
    </ErrorBoundary>
  );
}
```


#### 2. Errors NOT caught by Error Boundaries
| Error Type                   | Example                         | Caught by Error Boundary? |
| ---------------------------- | ------------------------------- | ------------------------- |
| Event handler errors         | `onClick()` throws an error     | No                        |
| Async errors                 | Promise rejection  - use try catch    | No                        |
| setTimeout errors            | Error inside `setTimeout()`     | No                        |
| Server-side rendering errors | Error during SSR                | No                        |
| Error Boundary's own errors  | Error inside fallback component | No                        |


**Example 3: API error (Not automatically caught)**

```js
async function fetchUsers() {
    const response = await fetch("/api/users");

    if (!response.ok) {
        throw new Error("API failed");
    }
}
```

You need to handle this using try...catch or explicitly forward the error to an Error Boundary.

<br>
<br>

> ### What is the difference between try catch block and error boundaries?

`Try catch` block works with `imperative code` whereas `error boundaries` are meant for `declarative code` to render on the screen.

For example, the try catch block used for below imperative code

```jsx
try {
  showButton();
} catch (error) {
  // ...
}
```

Whereas error boundaries wrap declarative code as below,

```jsx
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

So if an error occurs in a componentDidUpdate method caused by a setState somewhere deep in the tree, it will still correctly propagate to the closest error boundary.

**What are Error Boundaries?**

Special components that catch JavaScript errors in:

- Rendering
- Lifecycle methods
- Constructors of child components

They prevent the entire app from crashing by showing a fallback UI instead.

<br>
<br>

> ### Difference between lazy loading and code splitting

The main difference is that **Code Splitting is the technique of dividing your application code into smaller bundles, whereas Lazy Loading is the technique of loading those bundles only when they are needed.**

**Difference between Lazy Loading and Code Splitting**
| Code Splitting                               | Lazy Loading                                            |
| -------------------------------------------- | ------------------------------------------------------- |
| Divides the application into smaller chunks. | Loads a component or resource only when required.       |
| Focuses on breaking code into bundles.       | Focuses on when the code should load.                   |
| Reduces the initial JavaScript bundle size.  | Avoids loading unnecessary resources initially.         |
| Can be implemented using dynamic `import()`. | Can be implemented using `React.lazy()` and `Suspense`. |
| It is a bundling strategy.                   | It is a loading strategy.                               |


#### **1. Code Splitting example**

Using dynamic import:

```js
const loadDashboard = () => {
  import('./Dashboard');
};
```

Here, the Dashboard code is separated into a different chunk instead of being included in the main bundle.

#### **2. Lazy Loading example in React**

```js
// App.js
import React, { Suspense, lazy } from 'react';

const Dashboard = lazy(() => import('./Dashboard'));

function App() {
  return (
    <div>
      <h1>My App</h1>
      <Suspense fallback={<p>Loading Dashboard...</p>}>
        <Dashboard />
      </Suspense>
    </div>
  );
}

export default App;
```

Here:

- `React.lazy()` loads Dashboard only when React renders it.
- `Suspense` displays fallback UI while the component is loading.
- `import()` enables the bundler to create a separate chunk.

<br>

> ### Code spliting without lazy load

```js
import { useState } from 'react';

function App() {
  const [Dashboard, setDashboard] = useState(null);
  const [loading, setLoading] = useState(false);

  const loadDashboard = async () => {
    setLoading(true);

    try {
      const module = await import('./Dashboard');

      setDashboard(() => module.default);
    } catch (error) {
      console.error('Failed to load Dashboard:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <h1>Home Page</h1>

      <button onClick={loadDashboard}>
        Load Dashboard
      </button>

      {loading && <p>Loading...</p>}

      {Dashboard && <Dashboard />}
    </div>
  );
}

export default App;
```

Below is also an example

```js
async function handleExport() {
  const { exportToPDF } = await import('./pdfUtils');

  exportToPDF();
}
```

<br>

> ### React Patterns

**React Patterns** are reusable solutions or approaches used to solve common problems.

They help us write code that is:
- Reusable and maintainable.
- Scalable for large applications.
- Easy to test and debug.
- More modular with better separation of concerns.

<br>

#### 1. Container and Presentational Pattern - Separates business logic from UI rendering.

<details>

- **Container component**: Handles API calls, state, and business logic.
- **Presentational component**: Handles only UI rendering using props.

```js
// Container Component (Logic)
function UserContainer() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then(res => res.json())
      .then(data => setUsers(data));
  }, []);

  return <UserList users={users} />;
}

// Presentational Component (UI)
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

</details>

<br>

#### 2. HOC Pattern
A Higher Order Component (HOC) is a function that `takes a component and returns a new component`

<details>

```jsx
// HOC
function withMessage(Component) {
  return function () {
    return (
      <>
        <h2>Hello from HOC!</h2>
        <Component />
      </>
    );
  };
}

// Normal Component
function Welcome() {
  return <h3>Welcome to React</h3>;
}

// Enhance component using HOC
const EnhancedWelcome = withMessage(Welcome);

// Usage
function App() {
  return <EnhancedWelcome />;
}
```

</details>

#### What are the limitations with HOCs?

- **Prop Clashing:**

    - HOCs introduce new props to the wrapped component, and there's a potential for naming conflicts with existing prop names in the wrapped component. This can lead to unexpected behavior if not handled carefully.

- **Unintentional Re-renders:**

    - Some HOCs might cause unnecessary re-renders due to the way they handle props or state. This can impact the performance of the application, especially if not optimized.

- **Prop Drilling:**

    - If HOCs introduce props that are not used by the wrapped component but are only meant for internal functionalities, it might lead to prop drilling, where props are passed through multiple layers of components, making the code harder to maintain.

<br>

#### 3. Custom Hooks Pattern - Custom hooks allow us to extract and reuse stateful logic across multiple components.

<details>

```jsx
import { useState } from "react";

// Custom Hook
function useCounter() {
  const [count, setCount] = useState(0);

  const increment = () => setCount(count + 1);

  return { count, increment };
}

// Component 1
function Counter() {
  const { count, increment } = useCounter();

  return (
    <>
      <h2>{count}</h2>
      <button onClick={increment}>Increment</button>
    </>
  );
}

// Component 2
function AnotherCounter() {
  const { count, increment } = useCounter();

  return (
    <>
      <h2>{count}</h2>
      <button onClick={increment}>Increment</button>
    </>
  );
}
```

</details>

<br>

4. **Compound Components Pattern** : Multiple components work together to provide a single feature while sharing common state.

<details>

```js
import { useState } from "react";

function Tabs({ children }) {
  const [activeTab, setActiveTab] = useState(1);

  return (
    <div>
      {children.map((child, index) => (
        <button onClick={() => setActiveTab(index)}>
          {child.props.title}
        </button>
      ))}

      {children[activeTab]}
    </div>
  );
}

function Tab({ children }) {
  return <div>{children}</div>;
}

// Usage
function App() {
  return (
    <Tabs>
      <Tab title="Home">
        <h2>Home Content</h2>
      </Tab>

      <Tab title="Profile">
        <h2>Profile Content</h2>
      </Tab>

      <Tab title="Settings">
        <h2>Settings Content</h2>
      </Tab>
    </Tabs>
  );
}

export default App;
```

</details>

<br>

5. **Render Props Pattern**: A component receives a function as a prop and calls that function to decide what UI to render.

<details>

```js
function DataProvider({ render }) {
  const name = "Pradeep";

  return render(name);
}

function App() {
  return (
    <DataProvider render={(name) => <h1>Hello {name}</h1>} />
  );
}

export default App;
```

</details>

<br>

6. **Provider Pattern**: Uses React Context to share data across multiple components without passing props through every intermediate component.

<br>
<br>

> ### Since we have discussed many types of pattern which is best, and what are the advantage of one over the others

Let's compare all the patterns we discussed.

#### **1. Comparison of React Patterns**

| Pattern                  | Main purpose                  | Biggest advantage                                       |
| ------------------------ | ----------------------------- | ------------------------------------------------------- |
| Custom Hooks             | Reuse stateful logic          | Avoid logic duplication                                 |
| HOC                      | Enhance components            | Add functionality without modifying original components |
| Compound Components      | Build related UI components   | Flexible and reusable component APIs                    |
| Render Props             | Share logic through functions | Consumer controls rendering                             |
| Container/Presentational | Separate logic and UI         | Better maintainability                                  |
| Provider Pattern         | Share global state            | Avoid prop drilling                                     |
| Controlled Components    | Manage form inputs            | Predictable state and validation                        |
| State Reducer            | Manage complex state          | Centralized state transitions                           |


#### **2. Which pattern should you choose in a real-world project?**

| Requirement                          | Recommended pattern                  |
| ------------------------------------ | ------------------------------------ |
| Reuse API/business logic             | Custom Hooks                         |
| Authentication/authorization wrapper | HOC or route guards                  |
| Reusable Tabs/Dropdown/Accordion     | Compound Components                  |
| Dynamic UI rendering                 | Render Props                         |
| Separate business logic and UI       | Container/Presentational             |
| Global theme/authentication state    | Provider                             |

<br>
<br>

> ### React Hook Form Example, zod validation

<details>

```jsx
import { useEffect } from "react";
import { FieldErrors, useForm, useFieldArray } from "react-hook-form";
import { DevTool } from "@hookform/devtools";

let renderCount = 0;

type FormValues = {
  username: string;
  email: string;
  channel: string;
  address: {
    line1: string;
    line2: string;
  };
  age: number;
  dob: Date;
  phone: {
    number: string;
  }[];
};

export const RHFYouTubeForm = () => {
  const form = useForm<FormValues>({
    defaultValues: async () => {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users/1"
      );
      const data = await response.json();
      return {
        username: "Batman",
        email: data.email,
        channel: "",
        address: {
          line1: "",
          line2: "",
        },
        age: 0,
        dob: new Date(),
        phone: [{ number: "" }],
      };
    },
    mode: "onTouched",  // mode controls when validation runs for your form fields. it can be onChange, onBlur, onSubmit, all
  });

  const {
    register,
    control,
    handleSubmit,
    formState,
    watch,
    getValues,
    setValue,
    reset,
    trigger,
  } = form;

  const { fields, append, remove } = useFieldArray({
    name: "phone",
    control,
  });

  const {
    errors,
    isDirty,
    touchedFields,
    dirtyFields,
    isValid,
    isSubmitting,
    isSubmitted,
    isSubmitSuccessful,
    submitCount,
  } = formState;

  console.log({ errors, isDirty, touchedFields, dirtyFields, isValid });
  console.log({ isSubmitting, isSubmitted, isSubmitSuccessful, submitCount });

  const onSubmit = (data: FormValues) => {
    console.log("Form submitted", data);
  };

  const onError = (errors: FieldErrors<FormValues>) => {
    console.log("Form errors", errors);
  };

  const onReset = () => {
    reset();
  };

  const handleGetValues = () => {
    console.log("Get values", getValues("username")); // get the value of input having name "username"
  };

  const handleSetValue = () => {
    setValue("username", "", {  // set the value in the input naming the "username"
      shouldValidate: true,
      shouldDirty: true,
      shouldTouch: true,
    });
  };

  // const watchUsername = watch("username");
  useEffect(() => {
    const subscription = watch((value, { name, type }) =>
      console.log(value, name, type)
    );
    return () => subscription.unsubscribe();
  }, [watch]);

  useEffect(() => {
    if (isSubmitSuccessful) {
      reset(); // Reset is basically resetting the values to initial, if any value is passed then that value
    }
  }, [isSubmitSuccessful, reset]);

  renderCount++;
  return (
    <div>
      <h1>YouTube Form ({renderCount / 2})</h1>

      {/* <h2>Watched value: {watchUsername}</h2> */}

      {/* second argument of handleSubmit takes the error function, means when error comes then this will run */}
      <form onSubmit={handleSubmit(onSubmit, onError)}>
        <div className="form-control">
          <label htmlFor="username">Username</label>
          <input
            type="text"
            id="username"
            {...register("username", {
              required: { value: true, message: "Username is required" },
            })}
          />
          <p className="error">{errors.username?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="email">E-mail</label>
          <input
            type="email"
            id="email"
            {...register("email", {
              pattern: {
                value:
                  /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$/,
                message: "Invalid email format",
              },
              validate: {
                notAdmin: (fieldValue) => {
                  return (
                    fieldValue !== "admin@example.com" ||
                    "Enter a different email address"
                  );
                },
                notBlackListed: (fieldValue) => {
                  return (
                    !fieldValue.endsWith("baddomain.com") ||
                    "This domain is not supported"
                  );
                },
                emailAvailable: async (fieldValue) => {
                  const response = await fetch(
                    `https://jsonplaceholder.typicode.com/users?email=${fieldValue}`
                  );
                  const data = await response.json();
                  return data.length === 0 || "Email already exists";
                },
              },
            })}
          />
          <p className="error">{errors.email?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="channel">Channel</label>
          <input
            type="text"
            id="channel"
            {...register("channel", {
              required: { value: true, message: "Channel is required" },
            })}
          />
          <p className="error">{errors.channel?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="address-line1">Address Line 1</label>
          <input
            type="text"
            id="address-line1"
            {...register("address.line1", {
              required: { value: true, message: "Address is required" },
            })}
          />
          <p className="error">{errors.address?.line1?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="address-line2">Address Line 2</label>
          <input
            type="text"
            id="address-line2"
            {...register("address.line2", {
              required: { value: true, message: "Address is required" },
              disabled: watch("address.line1") === "",
            })}
          />
          <p className="error">{errors.address?.line2?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="age">Age</label>
          <input
            type="number"
            id="age"
            {...register("age", {
              valueAsNumber: true, // input gives default as string, but convert it as number
              required: { value: true, message: "Age is required" },
            })}
          />
          <p className="error">{errors.age?.message}</p>
        </div>

        <div className="form-control">
          <label htmlFor="dob">Date of Birth</label>
          <input
            type="date"
            id="dob"
            {...register("dob", {
              valueAsDate: true,
              required: { value: true, message: "Date of Birth is required" },
            })}
          />
          <p className="error">{errors.dob?.message}</p>
        </div>

        <div>
          <label>List of phone numbers</label>
          <div>
            {fields.map((field, index) => (
              <div className="form-control" key={field.id}>
                <input
                  type="text"
                  {...register(`phone.${index}.number` as const)}
                />

                {index > 0 && (
                  <button type="button" onClick={() => remove(index)}>
                    Remove
                  </button>
                )}
              </div>
            ))}
            <button
              type="button"
              onClick={() =>
                append({
                  number: "",
                })
              }
            >
              Add phone number
            </button>
          </div>
        </div>

        <button type="button" onClick={handleGetValues}>
          Get values
        </button>
        <button type="button" onClick={handleSetValue}>
          Set value
        </button>
        <button type="button" onClick={onReset}>
          Reset
        </button>
        {/* Here Trigger is use the run the schema validation (specific for channel input) on click */}
        <button type="button" onClick={() => trigger("channel")}>
          Validate channel
        </button>
        <button disabled={!isDirty || !isValid}>Submit</button>
      </form>

      <DevTool control={control} />
    </div>
  );
};
```
</details>

<br>
<br>

> ### What are the limitation of usecontextapi so we used the redux

1. Unnecessary Re-renders (Performance Issue)

<details>

**Problem** - When a context value changes, **all consuming components re-render**, even if they use only a small part of the state.

```jsx
import React, { createContext, useContext, useState } from "react";

const AppContext = createContext();

export default function App() {
  const [user, setUser] = useState("Pradeep");
  const [theme, setTheme] = useState("Light");

  console.log("App rendered");

  return (
    <AppContext.Provider
      value={{ user, theme, setUser, setTheme }}
    >
      <Profile />
      <Theme />
    </AppContext.Provider>
  );
}

function Profile() {
  const { user, setUser } = useContext(AppContext);

  console.log("Profile rendered");

  return (
    <div>
      <h2>Profile: {user}</h2>
      <button onClick={() => setUser("Rahul")}>
        Update Profile
      </button>
    </div>
  );
}

function Theme() {
  const { theme } = useContext(AppContext);

  console.log("Theme rendered");

  return <h2>Theme: {theme}</h2>;
}
```

If `theme` changes → components using only `user` also re-render.

**Redux advantage**
* Components subscribe to **only the slice they need**
* Uses selectors + memoization

</details>

<br>

2. Not Designed for Complex Global State

<details>

**Context API**

* Best for **static or low-frequency updates**

  * theme
  * auth user
  * language

**Redux**

* Handles:

  * large, deeply nested state
  * frequent updates
  * derived state
  * cross-feature dependencies

</details>

<br>

3. Debugging Is Hard

<details>

Context:

* No time-travel debugging
* No centralized state logs

Redux:

* Redux DevTools
* Action history
* Time travel debugging

</details>

<br>

4. Scalability & Maintainability Issues

<details>

With Context:

```text
AuthContext
ThemeContext
CartContext
UserContext
ProductContext
```

This leads to:

* Provider hell
* Tight coupling
* Harder refactoring

Redux:

* Centralized store
* Feature-based slices
* Predictable structure

</details>

5. Async & Side Effects Are Manual

<details>

Context:

```js
useEffect + fetch + setState
```

Redux:

```js
createAsyncThunk
sagas
RTK Query
```

✔ Cleaner async handling\
✔ Better error/loading states

</details>

<br>

> ### How we come up the situation where we needed the redux

**We don’t start with Redux.We adopt Redux when React’s local state and Context API stop scaling**.

1. Props Drilling Becomes Unmanageable

2. Context API Starts Causing Performance Issues

<details>

**Situation**

Context value updates frequently (e.g. filters, cart, notifications).

```js
<GlobalContext.Provider value={{ cart, filters, user }} />
```

**Problem**

* Every update triggers **all consumers to re-render**
* Hard to optimize

**Why Redux**

* Selective subscriptions
* Memoized selectors
* Better performance control

</details>

<br>

3. State Is Shared Across Unrelated Features

<details>

**Situation**

Same state used in:

* Header (cart count)
* Product page
* Checkout page
* Order summary

**Problem**

* Duplicated logic
* Sync issues

**Why Redux**

* Single source of truth
* Consistent data across the app

</details>

<br>

4. Async Logic Gets Messy

<details>

**Situation**

Many API calls:

* Loading
* Success
* Error
* Retry
* Cancellation

```js
useEffect(() => {
  setLoading(true);
  fetchData()
    .then(setData)
    .catch(setError)
    .finally(() => setLoading(false));
}, []);
```

**Problem**

* Repeated patterns
* Hard to debug
* Inconsistent states

**Why Redux**

* Thunks / RTK Query
* Standard async lifecycle
* Central error handling

</details>

<br>

5. Debugging & Traceability Become Important

<details>

**Situation**

* Bugs in production
* Hard to reproduce state issues

**Problem**

* No visibility into state changes
* No action history

**Why Redux**

* Redux DevTools
* Action logs
* Time-travel debugging

</details>

<br>
<br>

> ### We have below events in react
onKeyDown

onPaste

onClick

onInput

onChange

onSubmit - in form

onMouseLeave

onMouseOver

onDragStart

onDragOver

onDrop

<br>

> ### How to use the props and children in react

```jsx
function Layout({ title, children }) {
  return (
    <div>
      <h1>{title}</h1>
      <div>{children}</div>
    </div>
  );
}

function App() {
  return (
    <Layout title="Dashboard">
      <p>Welcome to your dashboard</p>
    </Layout>
  );
}
```

<br>

> ### If you have many useState in your components, what are the methods you can reduce

1. Use `useReducer`
2. Group State into a Single Object State
3. Lift State Up (Correct State Ownership)
4. Move Logic into Custom Hooks - You create the state in custom hook, then only single line added in every component, which is less code compare to earlier many useState.

<br>

> ### React 16.8 in which hooks were introduced February 6, 2019

> ### Features of React 18

1. Concurrency

<details>

A new concept & set of feature that help with state update prioritization, Urgent state updates can be prioritized over less urgent, long-taking (blocking) updates

Concurrency in React 18 means **React can prepare multiple UI updates at the same time and decide which one is more important to show first**, instead of blocking the UI with one long render.

**Why concurrency was needed**

Before React 18:
- Rendering was synchronous & blocking
- A heavy render could:
  - Freeze the UI
  - Delay typing, clicks, or animations

<br>

React 18 fixes this by **splitting rendering into chunks** and scheduling them smartly.

without concurrecny (ie <= React 17)
```js
setUser(u1) // first state update    
setShow(true) // second state update

// setUser is completed then setShow will be done
```


with concurrecny (ie >= React 18)
```js
setUser(u1) // Long taking state update is performed in the background
setShow(true) // whilst the urgent update can be prioritized
```
<br>

#### Key features built on concurrency
1. startTransition
2. useTransition


#### Real-world example

Search input with heavy filtering:
```jsx
onChange={(e) => {
  setSearch(e.target.value); // high priority

  startTransition(() => {
    setFilteredList(filterData(e.target.value)); // low priority
  });
}}
```

</details>

<br>

2. Automatic Batching Everywhere

<details>

**React 17 (Pre-Concurrent)**

In React 17 and earlier, **React only batched updates inside React event handlers**.

✔ Batched:

```jsx
function handleClick() {
  setCount(c => c + 1);
  setFlag(f => !f);
  // React 17 will re-render once
}
```

❌ Not batched:

```jsx
function increaseCounter(){
  setTimeout(() => {
    setCount(c => c + 1);
    setFlag(f => !f);
    // React 17 re-renders twice
  }, 0);
}
```

So outside React events (e.g., `setTimeout`, Promises, native DOM events), **updates were not batched**.

<br>

**React 18 (Automatic Batching Everywhere)**

React 18 introduced **automatic batching across all contexts** — not just event handlers.

Now the same code above becomes batched even inside:

✅ `setTimeout`\
✅ native event listeners\
✅ async callbacks\
✅ Promises

Example:

```jsx
function increaseCounter(){
  setTimeout(() => {
    setCount(c => c + 1);
    setFlag(f => !f);
    // React 18 batches them -> ONE re-render
  }, 0);
}
```

</details>

<br>

3. Strict Mode Changes (Dev Only)

<details>

**StrictMode** is a **development-only tool** that helps identify:

* Unsafe lifecycle methods
* Side effects in render
* Legacy APIs
* Code that will break with future concurrent features

👉 **It does NOT affect production builds.**

<br>

In **React 17**, Strict Mode mainly focused on **legacy warnings**.

* Warned about:

  * `componentWillMount`
  * `componentWillReceiveProps`
  * `componentWillUpdate`
* Detected:

  * Side effects in `render`
  * Unsafe lifecycles in class components

#### ❌ What React 17 did NOT do:

* ❌ Did **not** double-invoke effects
* ❌ Did **not** simulate re-mounting
* ❌ Did **not** stress-test for concurrent rendering

#### Example (React 17)

```jsx
useEffect(() => {
  console.log("mounted");
}, []);
```

➡️ Runs **once** in development.

<br>

React 18 introduced **new Strict Mode checks** to prepare apps for **Concurrent Rendering**.

#### Major Change: *Intentional Double Invocation*

In **development mode only**, React 18:

* **Mounts → Unmounts → Re-mounts components**
* Re-runs:

  * `useEffect`
  * `useLayoutEffect`
  * Component initialization logic

👉 This helps catch **non-idempotent side effects**.

<br>

🚫 Should You Disable Strict Mode?

❌ **No** (unless debugging legacy code)

Why?

* It exposes real bugs early
* Prevents memory leaks
* Prepares your app for concurrent features

</details>

<br>

4. Imporoved Suspense component

<details>

**Suspense** lets you declaratively handle **loading states** by telling React:

- “This part of the UI may suspend while waiting for something.”

```jsx
<Suspense fallback={<Loader />}>
  <Component />
</Suspense>
```

<br>

**React 17 – Suspense (Limited & Incomplete)**

In **React 17**, Suspense was **NOT a general data-fetching solution**.

What Suspense supported in React 17

✔ **Code splitting only**

* `React.lazy()` + `import()`

```jsx
const Profile = React.lazy(() => import('./Profile'));

<Suspense fallback={<Spinner />}>
  <Profile />
</Suspense>
```

✔ Worked well for **bundle loading**

<br>

#### ❌ What React 17 did NOT support

❌ Suspense for **data fetching**\
❌ Server-side Suspense streaming\
❌ Coordination with concurrent rendering\
❌ Transitions or UI interruption control

> Data-fetching Suspense was **experimental** and unsupported.

<br>

#### React 18 – Suspense Becomes a Core Feature

React 18 turns Suspense into a **first-class concurrent feature**.

#### 1️⃣ Suspense + Concurrent Rendering

* Rendering can **pause, resume, or restart**
* Suspense boundaries isolate slow parts of UI
* Prevents blocking the entire page

```jsx
<Suspense fallback={<Skeleton />}>
  <Comments />
</Suspense>
```

<br>

#### 2️⃣ Suspense for Data Fetching (Framework-Level)

React 18 officially supports Suspense **when used with compatible frameworks**:

✔ Next.js App Router\
✔ Relay\
✔ React Server Components

> ⚠️ React itself still doesn’t provide a built-in data-fetching API.

<br>

#### Important Behavioral Difference

#### React 17

* Suspense fallback **blocks render**
* No prioritization
* All-or-nothing UI

#### React 18

* Suspense boundaries are **interruptible**
* Only the suspended subtree falls back
* Rest of UI stays responsive

<br>

#### 🚫 Common Misconception

> “Suspense fetches data for you”

❌ False

✔ Suspense **coordinates async rendering**\
✔ Data fetching is done by libraries/frameworks

<br>

### Very Simple Suspense Data Fetching Example (React 18)

```js
import React, { Suspense } from "react";

// 1️⃣ Fake API
function fetchMessage() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve("Hello from Suspense 🚀");
    }, 2000);
  });
}

// 2️⃣ Simple cache
let message;
let promise;

// 3️⃣ Read function
function readMessage() {
  if (message) {
    return message;
  }

  if (!promise) {
    promise = fetchMessage().then((data) => {
      message = data;
    });
  }

  throw promise; // ⬅️ Suspense magic
}

// 4️⃣ Component
function Message() {
  const msg = readMessage();
  return <h2>{msg}</h2>;
}

// 5️⃣ App
export default function App() {
  return (
    <Suspense fallback={<h3>Loading...</h3>}>
      <Message />
    </Suspense>
  );
}

```
</details>

<br>

5. React server components

<br>

> ### How does react handles state management or different ways to manage state in react
1. useState
2. useRef
3. useReducer
4. Context API
5. Redux Toolkit

<br>

> ### We have parent, child and grandchild component, we can can pass data from parent to grandchild through props, but can we pass the component from parent to grandchild, if yes then how.

#### 1️⃣ Pass Component as a Prop (Most Common & Clean)
You pass the **component reference**, not JSX.

<details>

```jsx
// Parent.jsx
function Parent() {
  return (
    <Child RenderComponent={GrandChildUI} />
  );
}

function GrandChildUI() {
  return <h3>I am passed as a component</h3>;
}
```
<br>

```jsx
// Child.jsx
function Child({ RenderComponent }) {
  return (
    <div>
      <GrandChild RenderComponent={RenderComponent} />
    </div>
  );
}
```
<br>

```jsx
// GrandChild.jsx
function GrandChild({ RenderComponent }) {
  return (
    <div>
      <RenderComponent />
    </div>
  );
}
```
</details>

<br>

#### 2️⃣ Pass JSX (Element) Instead of Component

👉 Here you pass **already created JSX**.

<details>

```jsx
// Parent.jsx
function Parent() {
  return (
    <Child content={<GrandChildUI />} />
  );
}

function GrandChildUI() {
  return <h3>JSX passed from Parent</h3>;
}
```
<br>

```jsx
// Child.jsx
function Child({ content }) {
  return <GrandChild content={content} />;
}
```
<br>

```jsx
// GrandChild.jsx
function GrandChild({ content }) {
  return <div>{content}</div>;
}
```
</details>

<br>

### 3️⃣ Using `children` (Best Practice – Composition Pattern)

<details>

```jsx
// Parent.jsx
function Parent() {
  return (
    <Child>
      <GrandChildUI />
    </Child>
  );
}

function GrandChildUI() {
  return <h3>Passed using children</h3>;
}
```
<br>

```jsx
// Child.jsx
function Child({ children }) {
  return <GrandChild>{children}</GrandChild>;
}
```
<br>

```jsx
// GrandChild.jsx
function GrandChild({ children }) {
  return <div>{children}</div>;
}
```

</details>

<br>

> ### For the difference between the memo and useMemo
```
https://www.geeksforgeeks.org/difference-between-react-memo-and-usememo-in-react/
```

```js
import { useMemo } from 'react';

function TodoList({ todos, tab }) {
  const visibleTodos = useMemo(
    () => filterTodos(todos, tab),
    [todos, tab]
  );
  // ...
}
```


```js
function Child({ count }) {
  console.log("Child rendered");
  return <h2>Count: {count}</h2>;
}

export default React.memo(Child);
```

```js
const Child = React.memo(({ value }) => {
  console.log("Child rendered");
  return <div>{value}</div>;
});
```

<br>

> ### Note:

1. React in-line style has double bracket, `first` one is for the `dynamic value` and `second` one is that react wants value as `object`.
2. Joining label and input, we use `htmlFor=""`, not `for=""`.

    ```js
    <label htmlFor="email">Email:</label>
    <input id="email" type="email" />
    ```

<br>

> ### How to use the useEffect to api call with async

#### Incorrect Code

<details>

```js
import React, { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [data, setData] = useState({ hits: [] });

  useEffect(async () => {
    const result = await axios(
      "http://hn.algolia.com/api/v1/search?query=redux"
    );

    setData(result.data);
  }, []); // Incorrect: async directly in useEffect

  return (
    <ul>
      {data.hits.map(item => (
        <li key={item.objectID}>
          <a href={item.url}>{item.title}</a>
        </li>
      ))}
    </ul>
  );
}

export default App;
```
</details>

#### Correct Code

<details>

```js
import React, { useState, useEffect } from "react";
import axios from "axios";

function App() {
  const [data, setData] = useState({ hits: [] });

  useEffect(() => {
    const fetchData = async () => {
      const result = await axios(
        "http://hn.algolia.com/api/v1/search?query=redux"
      );

      setData(result.data);
    };

    fetchData();
  }, []); // Correct: async function inside useEffect

  return (
    <ul>
      {data.hits.map(item => (
        <li key={item.objectID}>
          <a href={item.url}>{item.title}</a>
        </li>
      ))}
    </ul>
  );
}

export default App;
```
</details>

<br>

- **`useEffect()` restrictions**:  
  The `useEffect` hook **must return either `undefined` or a cleanup function**, and nothing else.

- **Problem with using async directly in `useEffect`**:  
  If you declare `useEffect(async () => { ... })`, it will return a Promise, which React does not expect. This causes a warning like:  
  _"Warning: useEffect function must return a cleanup function or nothing. Promises and useEffect(async () => …) are not supported..."_

- **Why React warns you**:  
  React interprets any returned value from `useEffect` as a cleanup function. If it’s a Promise instead, this breaks the expected behavior.

<br>

> ### We can store data in const outside function in component, so it loaded first time, but no effect on rerender when state or prop change

<br>

> ### Hooks are stored in number which is the sequence declared in the code, not by the name.

<br>

> ### In react,  we have the loaders and actions in react-router, loaders for the get and actions for the rest, action is like earlier we create the form which have action like POST,PATCH etc which work on submit button, it is replaced by action of react-router

<br>

> ### Component and state optimizations
- If you have a piece of state that is initialized by an `expensive computation`, `use` the `state initializer function` `instead` of `executing it directly` because the expensive function will be run only once as it is supposed to. e.g:

```jsx
// instead of this which would be executed on every re-render:
const [state, setState] = React.useState(myExpensiveFn());

// prefer this which is executed only once:
const [state, setState] = React.useState(() => myExpensiveFn());
```


<details>


**Below is the further detail explanation**
When you provide a function to initialize state in `useState`, React will call that function only once during the initial render to set the initial state. This is useful for computationally expensive initializations.

Here's an example to demonstrate this:

```jsx
import React, { useState } from 'react';

function generateInitialCount() {
  console.log('Generating initial count');
  return 10;
}

function Counter() {
  const [count, setCount] = useState(generateInitialCount); // keep in mind, we havn used generateInitialCount not generateInitialCount()

  const increment = () => {
    setCount(count + 1);
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
    </div>
  );
}

export default Counter;
```

In this example, the `generateInitialCount` function will log "Generating initial count" to the console and return `10` as the initial state for `count`. This function is called only once during the initial render. Subsequent re-renders will not call `generateInitialCount` again; they will use the existing state.

If you `pass a function directly` to `useState` `without invoking` it, React will `treat it as` a `lazy initializer` and call it to get the initial state:

<br>

```jsx
const [count, setCount] = useState(() => generateInitialCount());
```

This is equivalent to:

```jsx
const [count, setCount] = useState(generateInitialCount);
```

Both approaches ensure that the initialization function runs only once during the first render. Subsequent state updates and re-renders will persist the state without calling the initialization function again.

<br>

**Below is my fruther details ask**

```
1. const [state, setState] = React.useState(myExpensiveFn());

2. const [state, setState] = React.useState(() => myExpensiveFn());

why 2 is most preferred method over 1, but you said both are same
```


I apologize for any confusion. The two lines are not the same, and the second method is preferred for a reason.

Here's the difference:

1. **First method**: `const [state, setState] = React.useState(myExpensiveFn());`
    - This immediately invokes `myExpensiveFn()` during each render and passes the result to `useState`.
    - This means `myExpensiveFn()` runs every time the component renders, which can be inefficient if the function is expensive.

2. **Second method**: `const [state, setState] = React.useState(() => myExpensiveFn());`
    - This passes a function to `useState`, and React will only call this function to get the initial state value during the initial render.
    - This approach ensures that `myExpensiveFn()` runs only once, making it more efficient.

The preferred method (2) ensures that the expensive computation is only done once, during the initial render, and not on every re-render. Here’s a quick comparison:

#### Example:

```jsx
import React, { useState } from 'react';

function myExpensiveFn() {
  console.log('Running expensive computation...');
  return 10;
}

function ExampleComponent() {
  // Method 1
  const [state1, setState1] = useState(myExpensiveFn());

  // Method 2
  const [state2, setState2] = useState(() => myExpensiveFn());

  return (
    <div>
      <p>State 1: {state1}</p>
      <p>State 2: {state2}</p>
    </div>
  );
}

export default ExampleComponent;
```

#### When you use Method 1:
- `myExpensiveFn()` runs every time `ExampleComponent` renders.

#### When you use Method 2:
- `myExpensiveFn()` runs only once during the initial render of `ExampleComponent`.

Method 2 is more efficient, especially if `myExpensiveFn()` involves heavy computations, network requests, or other expensive operations.

</details>


<br>

> ### useNavigation can be used, 
```jsx
import { useNavigation } from "react-router-dom";

function SomeComponent() {
  const navigation = useNavigation();
  navigation.state;
  navigation.location;
  navigation.formData;
  navigation.json;
  navigation.text;
  navigation.formAction;
  navigation.formMethod;
  navigation.formEncType;
}
```

navigation.state has idle → loading → idle, which can be used for loader (circle wala)

<br>


> ### In react, all synthetic events like focus,blur,and change bubbles except scroll

<br>


> ### useState is async
Multiple state updates inside an event handler function are **batched**, so they happen all at once, **causing only one re-render**. This means we can **not access a state variable immediately after updating it**. State updates are **async**. Since React 18, batching also happens in timeouts, promises, and native event handlers.


<br>


> ### How usestate is async
Basically, the thing is you don't get update value right after updating state.

**See all the console of the code after clicking both button**

```jsx
import { useState } from "react";

export function App() {
    const [count, setCount] = useState(0);
    const handleCount = () => {
        setCount(count + 1);
        console.log(count)
        setCount(count + 1);
        console.log(count)
        setCount(count + 1);
        console.log(count)
    };

    const handleCountCallback = () => {
        setCount(count => count + 1);
        console.log(count)
        setCount(count => count + 1);
        console.log(count)
        setCount(count => count + 1);
        console.log(count)
    };

    return (
        <div className="App">
            <div>
                <h2>Count Without useEffect</h2>
                <h3>Count: {count}</h3>
                <button onClick={handleCount}>Count++</button>
                <button onClick={handleCountCallback}>Count++ callback</button>
            </div>
        </div>
    );
}

```

### **Why `handleCount` only increases by 1 (not 3)?**

<details>

In `handleCount`, you're calling `setCount(count + 1)` three times in a row. However, React's state updates are **asynchronous** and **batched** for performance reasons. 

Here's the key points:
1. When you call `setCount(count + 1)`, the value of `count` inside the function refers to the **current state** at the time the function was executed (closure). 
2. Even though you call `setCount(count + 1)` multiple times, React batches these updates, effectively overwriting previous calls. Therefore, the final value of `count` after all three calls will reflect only **one increment** by the end of the render cycle.

</details>

<br>

### **Why `handleCountCallback` increases by 3?**

<details>

In `handleCountCallback`, you're using the callback form of `setCount`: 
```javascript
setCount(count => count + 1);
```

Here's why this works as expected:
1. The callback form of `setCount` ensures that you work with the **most recent state value** in each call.
2. React processes these updates sequentially, applying each callback to the updated state. This means:
   - The first call increments the state from `count` to `count + 1`.
   - The second call starts with the updated state and increments it again.
   - The third call starts with the new state and increments it once more.

Thus, the state ends up incrementing by 3.

</details>

<br>

> ### What is React?

React is an `open-source front-end JavaScript library` that is used for building user interfaces, especially for `single-page applications`

<br>


> ### What are the major features of React?
- JSX syntax, a syntax extension of JS that allows developers to write HTML in their JS code.
- VirtualDOM
- reusable/composable


<br>

> ### What are the advantages of React?
Below are the list of main advantages of React,

- Increases the application's performance with Virtual DOM.
- JSX makes code easy to read and write.
- It renders both on client and server side (SSR).
- Easy to integrate with frameworks (Angular, Backbone) since it is only a view library.
- Easy to write unit and integration tests with tools such as Jest.


<br>


> ### What are the limitations of React?
Apart from the advantages, there are few limitations of React too,

- React is just a view library, not a full framework.
- There is a learning curve for beginners who are new to web development.
- Integrating React into a traditional MVC framework requires some additional configuration.
- The code complexity increases with inline templating and JSX.
- Too many smaller components leading to over engineering or boilerplate.

<br>

> ### Pure React in HTML file, below we haven't used the JSX

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Hello React!</title>
  </head>
  <body>
    <div id="root"></div>

    <script
      src="https://unpkg.com/react@18/umd/react.development.js"
      crossorigin
    ></script>
    <script
      src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"
      crossorigin
    ></script>

    <script>
      function App() {
        // const time = new Date().toLocaleTimeString();
        const [time, setTime] = React.useState(new Date().toLocaleTimeString());

        React.useEffect(function () {
          setInterval(function () {
            setTime(new Date().toLocaleTimeString());
          }, 1000);
        }, []);

        return React.createElement("header", null, `Hello React! It's ${time}`);
      }

      const root = ReactDOM.createRoot(document.getElementById("root"));
      root.render(React.createElement(App));
    </script>
  </body>
</html>
```

<br>



> ### What is JSX?

- JSX stands for JavaScript XML.
- Basically it just provides the `syntactic sugar` for the `React.createElement(type, props, ...children)` function, 
- **In children, we can have children component or we can have the text which we want to show**

The `Babel convert the JSX to React.createElement to pure javascript`

In the example below, the text inside `<h1>` tag is returned as JavaScript function to the render function.

```jsx
export default function App() {
  return (
      <h1 className="greeting">{"Hello, this is a JSX Code!"}</h1>
  );
}
```

If you `don't use JSX syntax` then the respective JavaScript code should be written as below,

```jsx
import { createElement } from 'react';

export default function App() {
  return createElement(
    'h1',
    { className: 'greeting' },
    'Hello, this is a JSX Code!'
  );
}
```

**Do the below HTML code using react**
```html
<div id="container">
  <h1>Heading 1</h1>
  <h2>Heading 2</h2>
</div>
```

Below is the solution

<details>

```js
const heading1 = React.createElement(
  "h1",
  {
    id: "title1",
  },
  "Heading 1"
)

const heading2 = React.createElement(
  "h2",
  {
    id: "title2",
  },
  "Heading 2"
)

const conatiner = React.createElement(
  "div",
  {
    id: "container",
  },
  [heading1, heading2]
)

const root = ReactDOM.createRoot(
  document.getElementById("root")
)
root.render(container)
```

</details>
<br>

> ### What is the difference between Element and Component?

<details>

An Element is a `plain object`, describing what you want to appear on the screen in terms of the DOM nodes or other components. Elements can contain other Elements in their props. Creating a React element is cheap. Once an element is created, it cannot be mutated.

The JavaScript representation(Without JSX) of React Element would be as follows:

```jsx
const element = React.createElement("div", { id: "login-btn" }, "Login");
```

and this element can be simiplified using JSX

```jsx
<div id="login-btn">Login</div>
```

The above React.createElement() function returns an object as below:

```jsx
{
  type: 'div',
  props: {
    children: 'Login',
    id: 'login-btn'
  }
}
```

Finally, this element renders to the DOM using `ReactDOM.render()`.


Whereas a `component` can be declared in several different ways.

```jsx
const Button = ({ handleLogin }) => (
  <div id={"login-btn"} onClick={handleLogin}>
    Login
  </div>
);
```

Then JSX gets transpiled to a `React.createElement()` function tree:

```jsx
const Button = ({ handleLogin }) =>
  React.createElement(
    "div",
    { id: "login-btn", onClick: handleLogin },
    "Login"
  );
```

</details>

<br>

> ### Why should we not update the state directly?

If you try to update the state directly then it won't re-render the component.

```jsx
//Wrong
this.state.message = "Hello world";
```

Instead use setState() method. It schedules an update to a component's state object. When state changes, the component responds by re-rendering.

```jsx
//Correct
this.setState({ message: "Hello World" });
```

<br>

> ### Custom Hooks and its Rules

- Outsource `stateful logic into reusable functions`.
- Custom hooks is like `component but without JSX`.
- Custom hook also return something in component where we used, you just need the `return` in hook

Simple term : The custom hooks are the function which we can use in many components. It makes reuseability of functions.


#### 1. Always start the name with `use`

This is how React knows it’s a hook.

#### 2. Only call hooks at the top level

Just like with normal hooks, **don’t call custom hooks inside loops, conditions, or nested functions**.

```js
// ✅ valid
function MyComponent() {
  const { value } = useMyCustomHook();
}
```

```js
// ❌ invalid
if (someCondition) {
  useMyCustomHook(); // don't do this
}
```


#### 3. Only call hooks from React functions
> That means: React components or other custom hooks.

```js
// ✅ valid
function useMyHook() {
  const [count, setCount] = useState(0);
}
```

```js
// ❌ invalid
function regularJSFunction() {
  useState(0); // not allowed here
}
```

#### 4. Custom hooks can use other hooks

In normal js function. we can't use the hooks

```js
function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);

  const increment = () => setCount((c) => c + 1);
  const decrement = () => setCount((c) => c - 1);

  return { count, increment, decrement };
}
```
<br>

**Simple example of custom hooks**

```js
// useCounter.js

import { useState } from 'react';

function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount(prev => prev + 1);
  const decrement = () => setCount(prev => prev - 1);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}

export default useCounter;
```

```js
// CounterComponent.js

import React from 'react';
import useCounter from './useCounter';

function CounterComponent() {
  const { count, increment, decrement, reset } = useCounter(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={increment}>➕</button>
      <button onClick={decrement}>➖</button>
      <button onClick={reset}>🔄</button>
    </div>
  );
}

export default CounterComponent;
```


<br>

> ### Conditional rendering in React 

1. **Using `if` statement**

    ```jsx
    if (isLoggedIn) {
      return <Dashboard />;
    }
    return <Login />;
    ```

2. **Ternary operator (`? :`)**

    ```jsx
    {isLoggedIn ? <Dashboard /> : <Login />}
    ```

3. **Logical AND (`&&`)**

    ```jsx
    {isAdmin && <AdminPanel />}
    ```

4. **Switch-case style rendering**

    ```jsx
    switch (status) {
      case 'loading':
        return <Spinner />;
      case 'error':
        return <ErrorMessage />;
      case 'success':
        return <Success />;
      default:
        return null;
    }
    ```
<br>

**Can also be done with an object map for cleaner code:**

```jsx
const renderMap = {
  loading: <Spinner />,
  error: <ErrorMessage />,
  success: <Success />
};

return renderMap[status] || null;
```
<br>

> ### What is the difference between HTML and React event handling?

  1. In HTML, the event name usually represents in _lowercase_ as a convention:

       ```html
       <button onclick="activateLasers()"></button>
       ```

       Whereas in React it follows _camelCase_ convention:

       ```jsx harmony
       <button onClick={activateLasers}>
       ```

  2. In HTML, you can return `false` to prevent default behavior:

       ```html
       <a
         href="#"
         onclick='console.log("The link was clicked."); return false;'
       />
       ```

       Whereas in React you must call `preventDefault()` explicitly:

       ```javascript
       function handleClick(event) {
         event.preventDefault();
         console.log("The link was clicked.");
       }
       ```

  3. In HTML, you need to invoke the function by appending `()`
       Whereas in react you should not append `()` with the function name. (refer "activateLasers" function in the first point for example)

<br>



> ### How to pass a parameter to an event handler or callback?

  You can use an _arrow function_ to wrap around an _event handler_ and pass parameters:

  ```jsx
  <button onClick={() => handleClick(id)} />
  ```

  This is an equivalent to calling `.bind`:

  ```jsx
  <button onClick={handleClick.bind(this, id)} />
  ```

  Apart from these two approaches, you can also pass arguments to a function which is defined as arrow function

  ```jsx harmony
  <button onClick={handleClick(id)} />;
  handleClick = (id) => () => {
    console.log("Hello, your ticket number is", id);
  };
  ```

<br>


> ### What are synthetic events in React?

`SyntheticEvent` is a cross-browser wrapper around the browser's native event. Its API is same as the browser's native event, including `stopPropagation()` and `preventDefault()`, except the events work identically across all browsers. The native events can be accessed directly from synthetic events using `nativeEvent` attribute.


<br>


> ### trick in module.css in react

when we get the class which is not inside the component we use the global, like react router provide active class in route

```css
.nav :global(.active){
  background-color: #ffff;
}
```

<br>

> ### Module CSS

- General css is global in nature means whether we import in component or in app file. It will be applicable in all area, so to overcome this limitation, we use mdoule css

- CSS module let you use the same css class name in different files without worrying about naming clashes

- CSS files in which all class names and animation names are scoped locally by default.

- syntex of file => name.module.css, eg app.module.css

- In js, 

```js
import styles from "./app.module.css"

<h1 className={styles.txt}>Hello</h1>
```

- If CSS class have '-' inside its name, then className={classes['main-image']}

<br>

> ### We can use the JSON-Server to get temp backend in our frontend project.

<br>

> ### `useRef` vs `useState`

| Feature | `useRef` | `useState` |
|--------|----------|------------|
| Triggers re-render on change | ❌ No | ✅ Yes |
| Ideal for DOM access | ✅ Yes | ❌ No |
| Good for non-UI values (timers, IDs) | ✅ Yes | ❌ Not ideal |
| Recommended for UI/data logic | ❌ Not really | ✅ Yes |

<br>

**1 You don’t need a re-render** when the value changes.
   - `useRef` keeps a mutable object that doesn’t trigger a re-render when its `.current` value is updated.
   - Example: Tracking previous values, DOM elements, timers.

   ```js
   const countRef = useRef(0);
   countRef.current += 1; // Won't re-render
   ```
<br>

**2 You want to access DOM elements directly.**
   - Like using `ref` in vanilla JS.
   - Example: Focusing an input on load.

   ```js
   const inputRef = useRef();
   useEffect(() => {
     inputRef.current.focus();
   }, []);
   ```
<br>

**3 You need to keep track of values between renders without triggering re-renders.**
   - Useful for things like:
     - Timeout IDs
     - Scroll position
     - Previous props/state
     - Preventing stale closures

   ```js
   const timeoutRef = useRef(null);
   useEffect(() => {
     timeoutRef.current = setTimeout(...);
     return () => clearTimeout(timeoutRef.current);
   }, []);
   ```
<br>

**4 The value is part of UI logic.**
   - Like toggling visibility, managing form input values, updating lists, etc.

   ```js
   const [isVisible, setIsVisible] = useState(true);
   ```

<br>

> ### What are forward refs?

Ref forwarding is a feature that lets some components take a `ref` they `receive, and pass it further down to a child`.

The difference is between passing a ref as a **normal prop** and using React's special `ref`**attribute**.

In React 18, these are two different things.

### 1. Passing ref as a normal prop

```js
// Parent
function Parent() {
  const inputRef = useRef(null);

  return <Child inputRef={inputRef} />;
}

// Child
function Child({ inputRef }) {
  return <input ref={inputRef} />;
}
```

This works perfectly. But notice that we're passing `inputRef`, not `ref`.

<br>

### 2. Using forwardRef

Suppose you want to write:

```js
// Parent
function Parent() {
  const inputRef = useRef(null);

  return <Child ref={inputRef} />;
}
```

#### In React 18, `ref` is a `special attribute`. React does not pass it as an ordinary prop to function components.

Therefore, the child cannot receive it like this:

```js
function Child({ ref }) {
  return <input ref={ref} />;
}
```

Instead, we use `forwardRef`:

```js
const Child = forwardRef((props, ref) => {
  return <input ref={ref} />;
});
```

<br>

### 3. So why do we need forwardRef?

Because it provides a standard way to expose a child component's DOM element or imperative handle to its parent through React's special `ref` mechanism.

| Normal prop             | forwardRef                        |
| ----------------------- | --------------------------------- |
| `inputRef={inputRef}`   | `ref={inputRef}`                  |
| Ref is an ordinary prop | Ref is handled specially by React |
| No forwardRef needed    | forwardRef required               |
| Works in React 18       | Works in React 18                 |


<br>

> ### What is useImperativeHandle

`useImperativeHandle`, which is used `with forwardRef` when you want to `expose custom methods or properties` to the parent that uses the ref ie child component


**Example: Modal Component with useImperativeHandle**

- useImperativeHandle should return object having functions like method which we use in parent component

```ts
// child component

import React, {
  forwardRef,
  useImperativeHandle,
  useState,
} from 'react';

const Modal = forwardRef((props, ref) => {   //keep in mind ref does not come in props while using forward ref
  const [isOpen, setIsOpen] = useState(false);

  // Expose open and close methods
  useImperativeHandle(ref, () => ({
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  }));

  if (!isOpen) return null;

  return (
    <div style={styles.overlay}>
      <div style={styles.modal}>
        <p>This is a modal</p>
        <button onClick={() => setIsOpen(false)}>Close</button>
      </div>
    </div>
  );
});

export default Modal;

// Just for demo styling
const styles = {
  overlay: {
    position: 'fixed',
    inset: 0,
    backgroundColor: 'rgba(0,0,0,0.5)',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
  },
  modal: {
    backgroundColor: '#fff',
    padding: '1rem 2rem',
    borderRadius: '8px',
  },
};
```


```ts
// parent component
import React, { useRef } from 'react';
import Modal from './Modal';

function App() {
  const modalRef = useRef();

  return (
    <div>
      <h1>Hello!</h1>
      <button onClick={() => modalRef.current?.open()}>Open Modal</button>
      <Modal ref={modalRef} />
    </div>
  );
}
```

<br>

> ### When we will use the local state, usecontext, redux toolkit, and localstorage


#### When to use useState?

Use for local component state

When data is required only inside a particular component, use `useState`.

<br>

#### When to use useContext?

When `multiple components` need the `same data`, and you want to `avoid prop drilling`, use Context API.

**Real-world examples:**

- Theme (Dark/Light).
- Logged-in user information.
- Language preference.
- Authentication context.
- Application configuration.

<br>

#### When to use Redux Toolkit?

Use for complex application-wide state

When your application has complex shared state, multiple components need to update the same data, and you need predictable state management, Redux Toolkit is a good choice.

<br>

#### When to use localStorage?

Use for `persistent browser data`

When you want `data to survive` page `refreshes and browser restarts`, use localStorage.

<br>

> ### What is Virtual DOM? How Virtual DOM works?

The Virtual DOM (VDOM) is an `in-memory representation of Real DOM`.

The Virtual DOM works in three simple steps.

  1. Whenever any underlying data changes, the entire UI is re-rendered in Virtual DOM representation.
  2. Then the difference between the previous DOM representation and the new one is calculated.
  3. Once the calculations are done, the real DOM will be updated with only the things that have actually changed.


<br>


> ### What is the difference between Shadow DOM and Virtual DOM?
The Shadow DOM is a browser technology designed primarily for scoping variables and CSS in web components.\
The Virtual DOM is a concept implemented by libraries in JavaScript on top of browser APIs.

<br>

### Shadow DOM

<details>

The Shadow DOM is a part of the Web Components standard, providing `encapsulation for DOM and CSS` or `separate environment dom, css from global environment`. It allows developers to create components with their own isolated DOM tree and styles, preventing style and script interference from the rest of the document.

**Note:** Keep in mind that, agr custom component hum bnate h to uski css global css ko pollute/overwrite kr sakti h, so separete environment bnate h jo global environment or css ko pollute nhi karti.

#### Key Features:
- Encapsulation: Styles and scripts in a shadow DOM do not affect the rest of the document.
- Scoped Styles: CSS styles defined inside a shadow DOM are scoped to that shadow tree.
- DOM Isolation: Elements inside a shadow DOM are hidden from the main document's DOM tree.

#### Example of Shadow DOM:
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shadow DOM Example</title>
  <style>

  <style
</head>
<body>
  <p> Hi, im global p </p>
  <my-component></my-component>

  <script>
    class MyComponent extends HTMLElement {
      constructor() {
        super();
        const shadow = this.attachShadow({ mode: 'open' });
        shadow.innerHTML = `
          <style>
            p {
              color: blue;
            }
          </style>
          <p>Hello from Shadow DOM!</p>
        `;
      }
    }

    customElements.define('my-component', MyComponent);
  </script>
</body>
</html>
```

**In above example p of shadow colors will change only**

</details>

<br>

### Virtual DOM

<details>

The Virtual DOM is a concept used primarily in libraries like React to optimize UI rendering. It creates a lightweight in-memory representation of the actual DOM, allowing for efficient updates and re-renders.

#### Key Features:
- Performance: Minimizes direct DOM manipulations, which are costly operations.
- Diffing: Calculates the minimal set of changes needed to update the real DOM.
- Reconciliation: Efficiently updates the real DOM based on changes in the virtual DOM.

#### Example of Virtual DOM using Functional Components in React:
```jsx
import React, { useState } from 'react';
import ReactDOM from 'react-dom';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}

ReactDOM.render(<Counter />, document.getElementById('root'));
```
</details>

### Summary

The Shadow DOM focuses on encapsulation and isolation, while the Virtual DOM aims to optimize rendering performance.

<br>

> ### What is Lifting State Up in React?
When several components need to share the same changing data then it is recommended to lift the shared state up to their closest common ancestor. That means if two child components share the same data from its parent, then move the state to parent instead of maintaining local state in both of the child components.

Let say we have the user name, we are managing the name separately in both component and getting the value from api. instead of this we can lift state up to parent and pass the name to each child.

<br>


> ### Why fragments are better than container divs?
Below are the list of reasons to prefer fragments over container DOM elements,

- Fragments are a `bit faster` and `use less memory` by not creating an extra DOM node. This only has a real benefit on very large and deep trees.
- Some CSS mechanisms like Flexbox and CSS Grid have a special parent-child relationships, and `adding divs` in the middle makes it `hard to keep the desired layout`.
- The `DOM Inspector` is `less cluttered`.

fragments in JS

1. <></>

2. <React.fragment></React.fragment>

3. `<div></div>`


<br>

> ### What are Keyed Fragments?

The Fragments declared with the explicit <React.Fragment> syntax may have keys. The general use case is mapping a collection to an array of fragments as below,

```jsx
function Glossary(props) {
  return (
    <dl>
      {props.items.map((item) => (
        // Without the `key`, React will fire a key warning
        <React.Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </React.Fragment>
      ))}
    </dl>
  );
}
```

**Note**: key is the only attribute that can be passed to Fragment. In the future, there might be a support for additional attributes, such as event handlers.

<br>

> ### How to use innerHTML in React?
The `dangerouslySetInnerHTML` attribute is React's replacement for using `innerHTML` in the browser DOM. Just like `innerHTML`, it is risky to use this attribute considering cross-site scripting (XSS) attacks. You just need to pass a `__html` object as key and HTML text as value.

In this example MyComponent uses `dangerouslySetInnerHTML` attribute for setting HTML markup:

```js
function createMarkup() {
  return { __html: "First &middot; Second" };
}

function MyComponent() {
  return <div dangerouslySetInnerHTML={createMarkup()} />;
}
```


<br>


> ### Importance of Keys in React
Keys are significant in React because they aid in determining whether items in a list have been changed, updated, or removed. This process helps React to optimize the rendering by recycling existing DOM elements.

When an element's key changes, React will create a new component instance rather than update the current one. This is why keys need to be stable in a list.


<br>


> ### What is the impact of indexes as keys?

- **Keys help React identify which items have changed, are added, or are removed.**
- React uses keys to **track and optimize component updates**.
- If the **order of items changes** and **keys are based on index**, React may **re-render all items unnecessarily**, impacting performance.
- **Example scenario**:  
  - You have a list of posts.
  - You use the post index as the key.
  - A new post is inserted at the start of the list.
  - All keys shift, causing **all post components to re-render**.
- A better approach is to use a **unique ID** (like `post.id`) as the key.
- This way, React only **re-renders the new post**, not the entire list.

<br>


> ### prop-types - How to apply validation on props in React?

it is external package

The set of predefined prop types:

- PropTypes.number
- PropTypes.string
- PropTypes.array
- PropTypes.object
- PropTypes.func
- PropTypes.node
- PropTypes.element
- PropTypes.bool
- PropTypes.symbol
- PropTypes.any


The Equivalent Functional Component

```jsx
import React from "react";
import PropTypes from "prop-types";

function User({ name, age }) {
  return (
    <>
      <h1>{`Welcome, ${name}`}</h1>
      <h2>{`Age, ${age}`}</h2>
    </>
  );
}

User.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number.isRequired,
};
```

<br>

> ### What will happen if you use props in initial state?

<details>

```jsx
import React, { useState } from 'react';

const MyComponent = (props) => {
  // Don't do this! It breaks the principle of immutability with props.
  const [myState, setMyState] = useState(props.initialValue);

  // Rest of your component logic...

  return (
    <div>
      {/* Your component UI */}
    </div>
  );
};

export default MyComponent;
```
<br>

Above leads to unexpected behaviour.

This will work for the first time, state value sets to initial value, but when the component re-renders, at that time useState value of `mystate` do `not reset`. `During the rerender` the `state preserves` the previous state or value in it. So when `props` value `from` the `parent changes`, the `child gets rerendered` but it `don't have the updated value` in it.

<br>

below is the code you should better to use

```jsx
import React, { useState } from 'react';

const MyComponent = (props) => {
  // Don't do this! It breaks the principle of immutability with props.
  const [myState, setMyState] = useState(props.initialValue);

  useEffect(() => {
    // Update the state when the props change
    setMyState(props.initialValue);
  }, [props.initialValue]);

  // Rest of your component logic...

  return (
    <div>
      {/* Your component UI */}
    </div>
  );
};

export default MyComponent;
```

</details>

<br>

> ### console of component, also How to pretty print JSON with React?

```jsx
import React from 'react';

export function App(props) {

  const jsonData = {
    key1: 'value1',
    key2: 'value2',
    key3: {
      nestedKey1: 'nestedValue1',
      nestedKey2: 'nestedValue2'
    }
  };


  console.log(<PrettyPrintJSON data={jsonData} />)

  return (
    <div className='App'>
      <h1>Hello React.</h1>
      <h2>Start editing to see some magic happen!</h2>
      <PrettyPrintJSON data={jsonData} />
    </div>
  );
}

const PrettyPrintJSON = ({ data }) => {
  // Use JSON.stringify with third and fourth parameters for pretty printing
  const prettyJSON = JSON.stringify(data, null, 2);

  return (
    <pre>
      {prettyJSON}
    </pre>
  );
};

export default PrettyPrintJSON;
```

- when we see in the console, we see all the details of the components in the form of objects.

- we see the `$$typeof : Symbol(react.element)`, symbole is added here because the symbol can not be passed through the JSON. It prevents from XSS.


- In below code,

```js
 console.log(<PrettyPrintJSON data={jsonData} />)

 // or

  console.log(PrettyPrintJSON())
```

we can also `console or use in the code` in the form of function call, it gives the almost same output, but things will be different because React now don't see as component instance,  it sees as raw react element.

<br>

> ### How you implement Server Side Rendering or SSR?

React is already equipped to handle rendering on Node servers. A special version of the DOM renderer is available, which follows the same pattern as on the client side.

```jsx
import ReactDOMServer from "react-dom/server";
import App from "./App";

ReactDOMServer.renderToString(<App />);
```

This method will output the regular HTML as a string, which can be then placed inside a page body as part of the server response. On the client side, React detects the pre-rendered content and seamlessly picks up where it left off.

<br>

> ### How to loop inside JSX?

```jsx
<tbody>
  {items.map((item) => (
    <SomeComponent key={item.id} name={item.name} />
  ))}
</tbody>
```

<br>

> ### Abort controller in react

```jsx
import React, { useState, useEffect } from 'react';

const MyComponent = () => {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const abortController = new AbortController();
    const signal = abortController.signal;

    const fetchData = async () => {
      try {
        const response = await fetch('https://api.example.com/data', { signal });
        const result = await response.json();
        setData(result);
        setLoading(false);
      } catch (error) {
        if (error.name === 'AbortError') {
          console.log('Request was aborted');
        } else {
          console.error('Error fetching data:', error);
        }
      }
    };

    fetchData();

    return () => {
      // Cleanup function to abort the request when the component is unmounted
      abortController.abort();
    };
  }, []); // The empty dependency array ensures that the effect runs only once on mount

  return (
    <div>
      {loading && <p>Loading...</p>}
      {data && (
        <div>
          {/* Render your data here */}
          <p>{data.someProperty}</p>
        </div>
      )}
    </div>
  );
};

export default MyComponent;

```

<br>

> ### Is it possible to use React without rendering HTML?

  It is possible. Below are the possible options:

  ```jsx
  render() {
    return false
  }
  ```

  ```jsx
  render() {
    return true
  }
  ```

  ```jsx
  render() {
    return null
  }
  ```

  React version >=16.0.0:

  ```jsx
  render() {
    return []
  }
  ```

  ```jsx
  render() {
    return ""
  }
  ```

  React version >=16.2.0:

  ```jsx
  render() {
    return <React.Fragment></React.Fragment>
  }
  ```

  ```jsx 
  render() {
    return <></>
  }
  ```

  React version >=18.0.0:

  ```jsx
  render() {
    return undefined
  }
  ```
<br>

> ### How to focus an input element on page load?

```jsx
import React, { useEffect, useRef } from "react";

const App = () => {
  const inputElRef = useRef(null);

  useEffect(() => {
    inputElRef.current.focus();
  }, []);

  return (
    <div>
      <input defaultValue={"Won't focus"} />
      <input ref={inputElRef} defaultValue={"Will focus"} />
    </div>
  );
};

ReactDOM.render(<App />, document.getElementById("app"));
```

<br>

> ### What are the possible ways of updating objects in state in react?

1. Using the spread operator:

```jsx
const [state, setState] = useState({ key1: 'value1', key2: 'value2' });

const updateState = () => {
  setState(prevState => ({ ...prevState, key1: 'new value' }));
};

```

2. Using Object.assign():

```jsx
const [state, setState] = useState({ key1: 'value1', key2: 'value2' });

const updateState = () => {
  setState(prevState => Object.assign({}, prevState, { key1: 'new value' }));
};

```

3. Updating nested objects:
If your state contains nested objects, you should ensure immutability at each level:

```jsx
const [state, setState] = useState({ nested: { key1: 'value1', key2: 'value2' } });

const updateState = () => {
  setState(prevState => ({
    ...prevState,
    nested: { ...prevState.nested, key1: 'new value' }
  }));
};

```

<br>

> ### How to use https instead of http in create-react-app?

You just need to use `HTTPS=true` configuration. You can edit your `package.json` scripts section:

```js
"scripts": {
  "start": "set HTTPS=true && react-scripts start"
}
```

or just run `set HTTPS=true && npm start`


<br>


> ### How to update a component every second?

```jsx
import React, { useState, useEffect } from 'react';

const MyComponent = () => {
  const [counter, setCounter] = useState(0);

  useEffect(() => {
    // Set up an interval to update the component every second
    const intervalId = setInterval(() => {
      // Update the state to trigger a re-render
      setCounter(prevCounter => prevCounter + 1);
    }, 1000);

    // Clear the interval when the component is unmounted
    return () => clearInterval(intervalId);
  }, []); // The empty dependency array ensures the effect runs only once on mount

  return (
    <div>
      <p>Counter: {counter}</p>
    </div>
  );
};

export default MyComponent;
```

<br>


> ### How to programmatically trigger click event in React?
Same as we did for the focus, just replace focus with click

<br>

> ### What is the purpose of push() and replace() methods of history?

If you think of the `history` as an `array of visited locations`, `push()` will add a new location to the array and `replace()` will replace the current location in the array with the new one.

<br>


> ### How to pass params to history.push method in React Router v4?

```jsx
this.props.history.push({
  pathname: "/template",
  search: "?name=sudheer",
  state: { detail: response.data },
});
```
<br>

> ### What are the differences between redux-saga and redux-thunk?

Both _Redux Thunk_ and _Redux Saga_ take care of dealing with side effects. In most of the scenarios, Thunk uses _Promises_ to deal with them, whereas Saga uses _Generators_. Thunk is simple to use and Promises are familiar to many developers, Sagas/Generators are more powerful but you will need to learn them. But both middleware can coexist, so you can start with Thunks and introduce Sagas when/if you need them.


<br>


> ### Why are inline ref callbacks or functions not recommended?

If the ref callback is defined as an inline function, it `will get` `called twice` during updates, `first with null` and then `again with the DOM element`. This is because a new instance of the function is created with each render, so React needs to clear the old ref and set up the new one.

```jsx
// Less performant (creates a new function on every render)
const MyComponent = () => {
  const myInputRef = useRef(null);

  return <input ref={(input) => { myInputRef.current = input; }} />;
};

// More performant (assigns the ref once during initialization)
const MyComponent = () => {
  const myInputRef = useRef(null);

  return <input ref={myInputRef} />;
};
```
<br>
<br>

> ### What are default props?

The defaultProps can be defined as a property on the component to set the default values for the props. These default props are used when props not supplied(i.e., undefined props), but not for null props. That means, If you provide null value then it remains null value.

For example, let us create color default prop for the button component,

```jsx
function MyButton {
  // ...
}

MyButton.defaultProps = {
  color: "red",
};
```

If props.color is not provided then it will set the default value to 'red'. i.e, Whenever you try to access the color prop it uses the default value

<br>

> ### How to prevent component from rendering?
You can prevent component from rendering by returning null based on specific condition. This way it can conditionally render component.

```jsx
function Greeting(props) {
  if (!props.loggedIn) {
    return null;
  }

  return <div className="greeting">welcome, {props.name}</div>;
}
```

<br>

> ### What are the conditions to safely use the index as a key?
There are three conditions to make sure, it is safe use the index as a key.

- The list and items are static– they are not computed and do not change
- The items in the list have no ids
- The list is never reordered or filtered.


<br>

> ### Is it possible to use react without JSX?

Yes, JSX is not mandatory for using React. Actually it is convenient when you don’t want to set up compilation in your build environment. Each JSX element is just syntactic sugar for calling `React.createElement(component, props, ...children)`.

For example, let us take a greeting example with JSX,

```jsx
import React from 'react';

const MyComponent = (props) => {
  return React.createElement('div', null,
    React.createElement('h1', null, `Hello, ${props.name}!`),
    React.createElement('p', null, `Age: ${props.age}`)
  );
};

export default MyComponent;

```
<br>

> ### What is diffing algorithm?

React needs to use algorithms to find out how to efficiently update the UI to match the most recent tree.

The diffing algorithms is generating the `minimum number of operations to transform one tree into another`. However, the algorithms have a complexity in the order of O(n³) where n is the number of elements in the tree.

In this case, displaying 1000 elements would require in the order of one billion comparisons. This is far too expensive. Instead, React implements a heuristic O(n) algorithm based on two assumptions:

- Two elements of different types will produce different trees.
- The developer can hint at which child elements may be stable across different renders with a key prop.

<br>

> ### What is reconciliation?

`Reconciliation` is the process through which React updates the Browser DOM and makes React work faster. React use a `diffing algorithm` so that component updates are predictable and faster. React would first calculate the difference between the `real DOM` and the copy of DOM `(Virtual DOM)` when there's an update of components.\
React stores a copy of Browser DOM which is called `Virtual DOM`. When we make changes or add data, React creates a new Virtual DOM and compares it with the previous one. This comparison is done by `Diffing Algorithm`.\
Now React compares the Virtual DOM with Real DOM. It finds out the changed nodes and updates only the changed nodes in Real DOM leaving the rest nodes as it is. This process is called _Reconciliation_.

<br>

> ### What is React Fiber?

Fiber is the `new reconciliation engine` or `reimplementation of core algorithm` in React v16. The goal of React Fiber is to increase its suitability for areas like animation, layout, gestures, ability to pause, abort, or reuse work and assign priority to different types of updates; and new concurrency primitives.

Its main goals are:

  1. Ability to split interruptible work in chunks.
  2. Ability to prioritize, rebase and reuse work in progress.
  3. Ability to yield back and forth between parents and children to support layout in React.
  4. Ability to return multiple elements from render().
  5. Better support for error boundaries.

<br>

> ### What are the rules covered by diffing algorithm?

<details>

When diffing two trees, React first compares the two root elements. The behavior is different depending on the types of the root elements. It covers the below rules during reconciliation algorithm,

  1. **Elements Of Different Types**: Whenever the root elements have different types, React will tear down the old tree and build the new tree from scratch. For example, elements to , or from to of different types lead a full rebuild.

  2. **DOM Elements Of The Same Type**: When comparing two React DOM elements of the same type, React looks at the attributes of both, keeps the same underlying DOM node, and only updates the changed attributes. Lets take an example with same DOM elements except className attribute,

      ```html
        <div className="show" title="ReactJS" />

        <div className="hide" title="ReactJS" />
      ```
  3. **Component Elements Of The Same Type**: When a component updates, the instance stays the same, so that state is maintained across renders. React updates the props of the underlying component instance to match the new element, and calls componentWillReceiveProps() and componentWillUpdate() on the underlying instance. After that, the render() method is called and the diff algorithm recurses on the previous result and the new result.

  4. **Recursing On Children**: when recursing on the children of a DOM node, React just iterates over both lists of children at the same time and generates a mutation whenever there’s a difference. For example, when adding an element at the end of the children, converting between these two trees works well.

      ```html
      <ul>
        <li>first</li>
        <li>second</li>
      </ul>

      <ul>
        <li>first</li>
        <li>second</li>
        <li>third</li>
      </ul>
      ```

  5. **Handling keys**: React supports a key attribute. When children have keys, React uses the key to match children in the original tree with children in the subsequent tree. For example, adding a key can make the tree conversion efficient,

      ```html
      <ul>
        <li key="2015">Duke</li>
        <li key="2016">Villanova</li>
      </ul>

      <ul>
        <li key="2014">Connecticut</li>
        <li key="2015">Duke</li>
        <li key="2016">Villanova</li>
      </ul>
      ```

</details>

<br>


> ### What is the typical use case of portals?

**Portals** let you render a component’s **child elements outside of its parent’s DOM hierarchy — while keeping the same React component tree.**

React portals are very useful when a parent component has overflow: hidden or has properties that affect the stacking context (e.g. z-index, position, opacity) and you need to visually “break out” of its container.

For example, dialogs, global message notifications, hovercards, and tooltips.

```javascript
ReactDOM.createPortal(child, container);
```

The first argument is any render-able React child, such as an element, string, or fragment. The second argument is a DOM element.


<br>

> ### Controlled vs Uncontrolled component

**Uncontrolled component**: When we use ref, it don't control the internal stateof input with react, so it is called Uncontrolled component

**Controlled component**: When we use useState, we input field is called controlled component because their `Internal state is controlled by react`.

| Feature | Controlled | Uncontrolled |
|--------|------------|--------------|
| Value stored in | React state | DOM |
| Update method | `setState` | `ref` |
| Ideal for | Complex forms | Simple inputs |
| Validation | Easy to implement | Manual |
| Default value | `value` prop | `defaultValue` prop |



<br>

> ### How do you set default value for uncontrolled component?

In React, the value attribute on form elements will override the value in the DOM. With an uncontrolled component, you might want React to specify the initial value, but leave subsequent updates uncontrolled. To handle this case, you can specify a `defaultValue` attribute instead of `value`.


```jsx
render() {
  return (
    <form onSubmit={this.handleSubmit}>
      <label>
        User Name:
        <input
          defaultValue="John"
          type="text"
          ref={this.input} />
      </label>
      <input type="submit" value="Submit" />
    </form>
  );
}
```

The same applies for `select` and `textArea` inputs. But you need to use **defaultChecked** for `checkbox` and `radio` inputs.

<br>
<br>

> ### Concurrent mode or  Concurrent Rendering?
Concurrent rendering is a capability in React that allows it to start rendering an update, pause it, prioritize other updates, resume it later, or abandon it completely if a newer update arrives.

An important point: React can interrupt rendering, but it does not interrupt the commit phase. Once React starts committing changes to the DOM, that phase runs synchronously.

**. Important APIs related to Concurrent Rendering**

| API                | Purpose                                                         |
| ------------------ | --------------------------------------------------------------- |
| `useTransition`    | Marks state updates as non-urgent                               |
| `useDeferredValue` | Defers updating a value when rendering is expensive             |
| `Suspense`         | Shows fallback UI while waiting for supported asynchronous work |
| `startTransition`  | Marks updates as non-urgent outside the hook                    |

#### startTransition 

Here startTransition is directly imported from react, basically when we do not need the isPending

```js
import { startTransition, useState } from 'react';

function App() {
  const [input, setInput] = useState('');
  const [search, setSearch] = useState('');

  function handleClick(e) {
    const value = e.target.value;

    // Urgent update: keep typing responsive
    setInput(value);

    // Non-urgent update: expensive results rendering
    startTransition(() => {
      setSearch(value);
    });
  }

  return <button onClick={handleClick}>Profile</button>;
}
```


**Interview-ready definition:**

"Concurrent Rendering is a capability in React that allows React to prepare `multiple UI updates with different priorities`. It can `pause, resume, or abandon rendering work so that urgent interactions`, such as user input, remain responsive while expensive UI updates are processed in the background."


<br>

> ### What are the differences between useEffect and useLayoutEffect hooks?

- **Timing:** `useEffect` runs after the browser has `finished painting`, while `useLayoutEffect` runs `synchronously before` the browser `paints`. This means that useLayoutEffect can be used to measure and update layout in a way that feels more synchronous to the user.


- **Visual flicker** `useEffect` allows browser to paint the changes before running the effect, hence it may cause some `visual flicker`. `useLayoutEffect` synchronously runs the effect before browser paints and hence it will `avoid visual flicker`.


- **Error handling:** `useEffect` has a `built-in mechanism for handling errors` that occur during the execution of the effect, so that it does `not crash the entire application`. `useLayoutEffect does not have` this mechanism, and errors that occur during the execution of the effect will `crash the entire application`.


- Both `useEffect` and `useLayoutEffect` are React Hooks used to `run side effects` in functional components. However, they have key differences in **timing** and **execution order**.

<br>

#### 1. `useEffect` (Asynchronous & Non-blocking)

`useEffect` runs **asynchronously after the render** and does **not block** the browser from painting the UI. This makes it suitable for non-UI updates like **data fetching, logging, or setting up subscriptions**.

```jsx
import { useEffect, useState } from "react";

function Example() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log("useEffect: Runs after render");
  });

  return <button onClick={() => setCount(count + 1)}>Click {count}</button>;
}
```

<br>

#### 2. `useLayoutEffect` (Synchronous & Blocking)
`useLayoutEffect` runs **synchronously after the DOM updates but before the browser paints the UI**. This makes it useful for **layout measurements, animations, and UI adjustments**.

```jsx
import { useEffect, useLayoutEffect, useRef } from "react";

function Example() {
  const divRef = useRef(null);

  useLayoutEffect(() => {
    console.log("useLayoutEffect: Runs before paint");
    divRef.current.style.color = "red"; // Immediate UI update
  });

  useEffect(() => {
    console.log("useEffect: Runs after paint");
  });

  return <div ref={divRef}>Hello</div>;
}
```
<br>

### **When to Use Which?**
✅ **Use `useEffect`** when:
- You are fetching data (`fetch` API).
- You are subscribing to events (e.g., `addEventListener`).
- You are updating external states (e.g., logging, analytics).

✅ **Use `useLayoutEffect`** when:
- You need to **measure the DOM** before the next frame (e.g., `getBoundingClientRect()`).
- You are **synchronizing animations**.
- You are making **imperative UI changes** that should happen before the user sees the updated UI.

⚠️ **Tip:**  
- If you don’t need to **measure the layout or block rendering**, always prefer `useEffect` to avoid unnecessary UI blocking.

<br>


> ### What is strict mode in React?

`React.StrictMode` is a useful component for highlighting potential problems in an application. Just like `<Fragment>`, `<StrictMode>` does not render any extra DOM elements. It activates additional checks and warnings for its descendants. These checks apply for _development mode_ only.

<br>

> ### When react has aready class based system then why they have introduced functional component

#### 1. Simplicity and Readability:
* **Concise syntax:** Functional components are often shorter and easier to understand compared to their class-based counterparts.
* **No need for `this` keyword:** This eliminates potential confusion and reduces boilerplate code.
* **Focus on pure functions:** Functional components encourage a declarative style, making code more predictable and testable.

#### 2. State Management with Hooks:
* **useState:** Provides a straightforward way to manage component state within functional components.
* **useEffect:** Handles side effects like data fetching, subscriptions, and manual DOM manipulations.
* **Custom Hooks:** Enables reusable stateful logic, promoting code organization and reusability.

#### 3. Improved Performance:
* **Potential for optimization:** Functional components can often be optimized more easily due to their simpler structure.
* **Reduced overhead:** In some cases, functional components can have a slight performance advantage over class components.

#### 4. Better Code Organization and Reusability:
* **Custom Hooks:** Allow for encapsulating complex stateful logic, making code more modular and reusable.
* **Improved composability:** Functional components can be easily combined and nested, leading to more flexible component structures.

#### 5. Community Adoption and Ecosystem:
* **Widespread usage:** Functional components have become the preferred choice for many React developers.
* **Rich ecosystem:** A growing number of libraries and tools are designed to work seamlessly with functional components and Hooks.

#### Key Differences

| Feature          | Functional Component            | Class Component                 |
| ---------------- | ------------------------------- | ------------------------------- |
| Syntax           | JavaScript function             | ES6 class                       |
| State            | `useState`                      | `this.state`                    |
| `this` keyword   | Not required                    | Required in many cases          |
| Lifecycle logic  | Hooks                           | Separate lifecycle methods      |
| Code complexity  | Generally simpler               | Generally more verbose          |
| Hooks            | Supported                       | Not supported                   |
| Error boundaries | Cannot directly implement       | Supported                       |


<br>

#### Lifecycle comparison

| Class component        | Functional component                |
| ---------------------- | ----------------------------------- |
| `componentDidMount`    | `useEffect(() => {}, [])`           |
| `componentDidUpdate`   | `useEffect(() => {}, [dependency])` |
| `componentWillUnmount` | Cleanup function inside `useEffect` |

<br>

> ### Why should component names start with a capital letter?
If you are rendering your component using JSX, the name of that component has to begin with a capital letter otherwise React will throw an error as an unrecognized tag. This convention is because only HTML elements and SVG tags can begin with a lowercase letter.

<br>

> ### What is Flux?

Flux is an **architecture pattern** to manage application `state` using a `unidirectional (one-way) data flow`.

In simple words, Flux provides a `structured way to manage shared data in an application`.

<br>

#### Why do we need Flux

Imagine an e-commerce application:

- Cart data is required in the Navbar.
- Cart data is required on the Cart page.
- Cart data is required on the Checkout page.

Instead of managing the same data separately in different components, we can maintain it in a central Store.

Flux helps us manage this shared data in a structured way.

<br>

#### Main components of Flux

Flux has four main components:

| Component  | Responsibility                              |
| ---------- | ------------------------------------------- |
| Action     | Describes what happened.                    |
| Dispatcher | Sends actions to registered stores.         |
| Store      | Holds application state and business logic. |
| View       | Displays data and triggers actions.         |

<br>

#### Flux data flow

Suppose a user clicks an Increment button.
1. User clicks the button in View.
2. View creates an Action, such as INCREMENT.
3. Dispatcher receives the action.
4. Dispatcher forwards the action to the Store.
5. Store updates its state.
6. View receives updated data and re-renders.

This is called **unidirectional data flow** because data moves in one direction.

<br>

#### Example in JavaScript

A simplified educational example:

```js
// Store
let count = 0;

function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT":
      return state + 1;

    case "DECREMENT":
      return state - 1;

    default:
      return state;
  }
}

// Dispatcher
function dispatch(action) {
  count = reducer(count, action);
  console.log(count);
}

// Actions
dispatch({ type: "INCREMENT" }); // 1
dispatch({ type: "INCREMENT" }); // 2
dispatch({ type: "DECREMENT" }); // 1
```

This demonstrates the basic idea of actions updating centralized state. It is not a complete implementation of the original Flux architecture.

<br>

#### When should we use Flux?
- When an application needs centralized state management.
- When multiple components share the same data.
- When we want predictable, one-way data flow.
- When we want a structured approach to state updates.

For a small React application, Context API + `useReducer` may be sufficient. For more complex state management, Redux Toolkit is a good option.

**Redux toolkit is based on this architecture**

<br>

> ### How to combine multiple inline style objects?
You can use the spread operator in regular React:

```jsx
<button style={{...styles.panel.button, ...styles.panel.submitButton}}>{'Submit'}</button>
```

<br>

> ### How to avoid using relative path imports in create-react-app?
we can use the "~" which points towards the root directory


<br>

> ### Why does React emphasize on unidirectional data flow?
It is also known as one-way data flow, which means the data has one, and only one way to be transferred to other parts of the application. In essence, this means child components are not able to update the data that is coming from the parent component. In React, data coming from a parent is called props.


<br>

> ### Why to avoid using setState() after a component has been unmounted?

- Calling setState() after a component has unmounted will emit a warning. The "setState warning" exists to help you catch bugs, because calling setState() on an unmounted component is an indication that your app/component has somehow failed to clean up properly.
- Specifically, calling setState() in an unmounted component `means` that your `app is still holding a reference to the component after the component has been unmounted` - which often `indicates a memory leak`.

<br>

> ### Differentiate between stateful and stateless components?
- Stateful and stateless components have many different names. They are also known as: `Container vs Presentational components` and `Smart vs Dumb components`.
- The literal difference is that one has state, and the other does not. That means the stateful components are keeping track of changing data, while stateless components print out what is given to them via props, or they always render the same thing.

<br>
<br>

> ### Below is trick to optimize the slowcomponent or we say that we prevent the rerendering of the slow component without the useMemo or useCallback

<details>

```jsx
import { useState } from "react";

function SlowComponent() {
  // If this is too slow on your maching, reduce the `length`
  const words = Array.from({ length: 100_000 }, () => "WORD");
  return (
    <ul>
      {words.map((word, i) => (
        <li key={i}>
          {i}: {word}
        </li>
      ))}
    </ul>
  );
}

function Counter({ children }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>

      {children}
    </div>
  );
}

export default function Test() {
  // const [count, setCount] = useState(0);
  // return (
  //   <div>
  //     <h1>Slow counter?!?</h1>
  //     <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>

  //     <SlowComponent />
  //   </div>
  // );

  return (
    <div>
      <h1>Slow counter?!?</h1>
      <Counter>
        <SlowComponent />
      </Counter>
    </div>
  );
}
```

</details>

In commented it is earlier version, the non-commented is optimized version.

It's re-rendered is optimized, you can check it in profiler.

It works because, The component has been passed as a children prop, and so what this means is that this component here was actually created before the Counter component re-rendered. And so therefore, there's no way in which this component could have been affected by the state change in the counter. 


<br>

> ### What is the difference between React Node, React Element, and a React Component?

| Concept           | What It Represents                                      | Example |
|------------------|------------------------------------------------|---------|
| **React Node**   | Anything that React can render, including elements, components, numbers, strings, `null`, `undefined` | `'Hello'`, `42`, `<div>Test</div>` |
| **React Element** | An object describing a UI structure, created via JSX or `React.createElement()` | `<h1>Hello</h1>` |
| **React Component** | A function or class that returns React Elements | `function MyComponent() { return <h1>Hello</h1>; }` |

<br>

> ### Explain what React hydration is

React hydration is the process of attaching event listeners and making a server-rendered HTML page interactive on the client side. When a React application is server-side rendered, the HTML is sent to the client, and React takes over to make it dynamic by attaching event handlers and initializing state. This process is called hydration.

<br>

> ### Difference between useTransition useDeferredValue

#### useDeferredValue hook

video 
```
https://www.youtube.com/watch?v=jCGMedd6IWA
```

Defer means it to be execute at the end, when the react is free, let say you have heavy computation which freezes the UI, we want the react to do all the task and at the end when its free, it do the heavy compuation task without freezing the UI.

useDeferred kehta h tum use wo state do bhaut jaldi change hota h me tumhe uski ek same value ki copy dunga. aur usko value ko tab hi me update krunga jab browser free hoga

When a React state update causes a **slow re-render** (e.g., filtering a large list or expensive UI updates), `useDeferredValue` helps by:
- **Prioritizing user interactions** (e.g., typing in an input field).
- **Delaying expensive updates** until the browser is idle.
- **Improving perceived performance** (UI feels snappier).


#### Example: Search with Large List Filtering
Imagine filtering a large list based on user input. Without `useDeferredValue`, typing can feel sluggish.

##### Without `useDeferredValue` (Slow UI)
```jsx
import { useState } from "react";

function Search() {
  const [query, setQuery] = useState("");

  const filteredItems = heavyFilteringFunction(query); // Expensive operation

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {filteredItems.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </>
  );
}
```

**Issue**: Every keystroke **immediately triggers expensive filtering**, causing lag in both input text UI and filtereditems list


#### With `useDeferredValue` (Smoother UI)
```jsx
import { useState, useDeferredValue } from "react";

function Search() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query); // Defers expensive filtering

  const filteredItems = heavyFilteringFunction(deferredQuery);

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>
        {filteredItems.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </>
  );
}
```

Ab kya hoga jaise hi jo bhi value hum input me type karenge, wo turant input me dikh jayega meanwhile list abhi bhi purana data dikhayegi, but jaise hi type krna stop karenge then list bhi updated ho jayegi without blocking the UI


useDeferred is different from debounce because in debounce the function runs after certain time, but deferred happens when browser is free.


#### When to Use `useDeferredValue`?
- You have **expensive computations** triggered by fast-changing state (e.g., filtering, sorting).  
- You want to keep the UI **responsive while processing background updates**.  

❌ **Avoid `useDeferredValue` when:**  
- The update **must happen immediately** (e.g., form validation, real-time feedback).  

<br>

> ### useTransition Hook

In Simple words, Let say you have two state updates one is fast state update and other is slow state update in same function, by default there is batching and both state are executed at a time and sync form, but you want fast state to execute first and make UI responsive and the slow state update then we use the useTransition hook.

When React state updates:

* Some updates are **urgent** (like typing in input, clicking button)
* Some updates are **slow / heavy** (like filtering huge data, changing big UI sections)

If heavy updates happen immediately → **UI freezes**.

`useTransition` solves this by telling React:

> "Do this heavy update in background. Keep UI interactive."

<br>

**✅ Example Use Case**

**Typing in a search input** but the **filtered list** is big.

You want:

* Input typing → **smooth**
* List update → **can happen slightly later**

<br>

**How it’s used**

```jsx
import { useState, useTransition } from "react";

function Search() {
  const [query, setQuery] = useState("");
  const [list, setList] = useState(bigDataList);

  const [isPending, startTransition] = useTransition();

  function handleSearch(e) {
    setQuery(e.target.value); // urgent update

    startTransition(() => {
      // non-urgent update
      const filtered = bigDataList.filter(item =>
        item.toLowerCase().includes(e.target.value.toLowerCase())
      );
      setList(filtered);
    });
  }

  return (
    <>
      <input value={query} onChange={handleSearch} />
      {isPending && <p>Updating list...</p>}
      <ul>
        {list.map(item => <li key={item}>{item}</li>)}
      </ul>
    </>
  );
}
```

<br>

**What is returned?**

| value                       | meaning                                                      |
| --------------------------- | ------------------------------------------------------------ |
| `isPending`                 | `true` while transition is in progress (you can show loader) |
| `startTransition(callback)` | Wrap your slow state updates here                            |

<br>

Jab hum `useTransition` use karte hain aur ek hi event handler mein do state updates karte hain, toh dono updates event handler ke during schedule ho jaati hain, lekin React unhe same priority par process nahi karta. Urgent update, jaise `setCount()`, ko React higher priority deta hai, jisse uska rendering aur commit pehle ho sakta hai aur user ko fast UI update dikh jaata hai. Meanwhile, transition wali state update bhi schedule hoti hai, but React uske rendering work ko lower priority par process karta hai. Fast UI show hone ke baad React slow update ki rendering continue karta hai, aur agar beech mein koi urgent user interaction aata hai, toh React slow rendering ko pause ya interrupt karke urgent work handle kar sakta hai, phir slow rendering resume kar sakta hai. So, **dono updates schedule ho jaati hain, but React urgent update ko priority deta hai, aur transition update ki rendering baad mein interruptible manner mein hoti hai—ye parallel execution nahi hai, balki priority-based scheduling hai.**


<br>

Ab `useDeferredValue aur useTransition` ka `difference` ye hai ki useTransition aapko state update ko low priority mark karne ka control deta hai, jabki useDeferredValue kisi existing value ke updated version ko defer karne deta hai.

<br>

> ### Create your own useState hook for your new vanilla javascript project.

```js
function useState(initialState) {
  let state = initialState;
  function setState(newState) {
    //we can also add few conditions to validate the data.
    state = newState;
    render(); //your custom method to trigger page refresh on state change
  }
  return [state, setState];
}
```
<br>

> ### Scenario Based - Dynamic Nested List Rendering

```js
const data = [
  {
    name: "Item 1",
    children: [
      {
        name: "Subitem 1.1",
        children: [
          { name: "Subsubitem 1.1.1", children: [] },
          { name: "Subsubitem 1.1.2", children: [] },
        ],
      },
      { name: "Subitem 1.2", children: [] },
    ],
  },
  {
    name: "Item 2",
    children: [
      { name: "Subitem 2.1", children: [] },
      { name: "Subitem 2.2", children: [] },
    ],
  },
];
```

Solution -

```js
import React from "react";

function NestedList({ data }) {
  const renderNestedItems = (items) => {
    return (
      <ul>
        {items.map((item, index) => (
          <li key={index}>
            {item.name}
            {item.children.length > 0 && renderNestedItems(item.children)}
          </li>
        ))}
      </ul>
    );
  };

  return (
    <div>
      <h2>Nested List</h2>
      {renderNestedItems(data)}
    </div>
  );
}

export default NestedList;
```

<br>

> ### useCallback hook

**Purpose:**
`useCallback` **memoizes a function**, meaning it returns the *same function instance* between renders unless its dependencies change.

```jsx
const memoizedFn = useCallback(() => {
  // function logic
}, [dependencies]);
```

<br>

### Without `useCallback` (Problem Version) → unnecessary child re-renders.

```jsx
import React, { useState } from "react";

const Child = React.memo(({ onClick }) => {
  console.log("🧒 Child rendered");
  return <button onClick={onClick}>Increment from Child</button>;
});

export default function App() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  // 👇 Function recreated every render
  const handleClick = () => setCount((c) => c + 1);

  console.log("👨‍💻 Parent rendered");

  return (
    <div style={{ padding: 20 }}>
      <h2>Count: {count}</h2>
      <input
        placeholder="Type something"
        value={text}
        onChange={(e) => setText(e.target.value)}
      />
      <Child onClick={handleClick} />
    </div>
  );
}
```

In console you will see
```
👨‍💻 Parent rendered
🧒 Child rendered
👨‍💻 Parent rendered
🧒 Child rendered
```

Even though you only changed `text`, not `count`,\
👉 **the child still re-rendered!**

**Why?**\
Because `handleClick` was **recreated** on every render, so React sees it as a *new prop reference*.

`React.memo` compares props shallowly, and since `onClick` (a function) changes reference each time, the memoized child still re-renders.

<br>

### ✅ With `useCallback` (Optimized Version) → optimized, child re-renders only when needed.

```jsx
import React, { useState, useCallback } from "react";

const Child = React.memo(({ onClick }) => {
  console.log("🧒 Child rendered");
  return <button onClick={onClick}>Increment from Child</button>;
});

export default function App() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  // 👇 Stable reference, only changes when dependencies change
  const handleClick = useCallback(() => {
    setCount((c) => c + 1);
  }, []); // no deps → never changes

  console.log("👨‍💻 Parent rendered");

  return (
    <div style={{ padding: 20 }}>
      <h2>Count: {count}</h2>
      <input
        placeholder="Type something"
        value={text}
        onChange={(e) => setText(e.target.value)}
      />
      <Child onClick={handleClick} />
    </div>
  );
}
```

Now type something in the input again:
```
👨‍💻 Parent rendered
👨‍💻 Parent rendered
```

<br>

🧒 **No child re-render!** 🎉\
Because the function reference (`handleClick`) is the **same** between renders.

When you click the child button, count updates and you’ll see:

```
👨‍💻 Parent rendered
🧒 Child rendered
```

— expected, because `count` changed.

<br>

#### The Key Takeaway

| Without useCallback             | With useCallback                |
| ------------------------------- | ------------------------------- |
| Function recreated every render | Function stable between renders |
| Memoized child still re-renders | Memoized child skips re-render  |
| Causes wasted renders           | Prevents unnecessary renders    |

<br>

### Extra Tip: When You Don’t Need It

If your child **is not wrapped in `React.memo`**, or the function **isn’t passed as a prop**, then `useCallback` gives **no benefit** — it just adds unnecessary complexity.

<br>

> ### Quick Rule of Thumb, when you are using react.memo in child then

- If prop is a **function** → use `useCallback`
- If prop is an **object or array** → use `useMemo` (Below is the code)
- If prop is an **object or array in useState** → Then during rerender useState value do not gets updated of parent, or object reference do not change, then the passed value in child remain same then React.memo in child work efficiently
- If prop is a **primitive (string, number, boolean)** → no need, React compares by value, you can use React.memo directly

<br>

> ### memo in the case of object pass in the child

Let’s explore what happens when you pass a **nested object** (or any object/array) as a prop to a memoized child

```jsx
// Child Component
const Child = React.memo(({ data }) => {
  console.log("🧒 Child rendered");
  return <div>Value: {data.value}</div>;
});
```

<br>

#### ❌ Case 1: Passing Object Directly (Without useMemo)

```jsx
import React, { useState } from "react";

export default function App() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  // 👇 New object every render
  const userData = { value: count };

  console.log("👨‍💻 Parent rendered");

  return (
    <div>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type something"
      />
      <Child data={userData} />
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
    </div>
  );
}
```

<br>

You’ll see:
```
👨‍💻 Parent rendered
🧒 Child rendered
👨‍💻 Parent rendered
🧒 Child rendered
```

😬 Even though you only changed `text`, **Child re-rendered again**.

<br>

**Why?** Because:

```js
const userData = { value: count };
```

creates a **new object reference** on every render.

Even though `{ value: 0 }` looks the same, React compares props **shallowly** (`===` comparison).
Since object references differ each time → React.memo sees it as “changed”.

<br>

#### ✅ Case 2: Fix with `useMemo`

We stabilize the **object reference**.

```jsx
import React, { useState, useMemo } from "react";

const Child = React.memo(({ data }) => {
  console.log("🧒 Child rendered");
  return <div>Value: {data.value}</div>;
});

export default function App() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  // ✅ Object reference stable unless count changes
  const userData = useMemo(() => ({ value: count }), [count]);

  console.log("👨‍💻 Parent rendered");

  return (
    <div>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type something"
      />
      <Child data={userData} />
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
    </div>
  );
}
```

<br>

#### What Happens Now

When you type in the input:

```
👨‍💻 Parent rendered
```

🧒 Child **doesn’t render** anymore!
Because `userData` object reference is **stable** until `count` changes.

When you click “Increment”:

```
👨‍💻 Parent rendered
🧒 Child rendered
```

— expected, since `count` changes.

<br>

#### Takeaways

| Problem                                | Solution                   | Hook          |
| -------------------------------------- | -------------------------- | ------------- |
| Function recreated on every render     | Memoize function reference | `useCallback` |
| Object/Array recreated on every render | Memoize value reference    | `useMemo`     |

<br>

> ### What are the ways in which we can import dynamically in react


**1. Using `React.lazy()` (for components)**

```jsx
import React, { Suspense } from "react";

const LazyComponent = React.lazy(() => import("./LazyComponent"));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

* Only works for **default exports**.
* Must be wrapped inside `Suspense`.

<br>

**2. Dynamic `import()` without React.lazy (general-purpose)**

You can **dynamically import any module** (not just React components):

```javascript
async function loadModule() {
  const module = await import("./utils");
  module.someFunction();
}

loadModule();
```

* Can be used **anywhere**, not just components.
* Works with **named exports** too:

```javascript
const { someFunction } = await import("./utils");
someFunction();
```

<br>

**3. Conditional dynamic import**

You can dynamically import **based on a condition**:

```javascript
async function loadComponent(type) {
  if (type === "A") {
    const ComponentA = (await import("./ComponentA")).default;
    return ComponentA;
  } else {
    const ComponentB = (await import("./ComponentB")).default;
    return ComponentB;
  }
}
```

* Useful for **feature flags**, **user roles**, or **route-based loading**.

<br>

**4. Lazy loading images/assets**

You can also dynamically import **images, JSON, or other assets**:

```javascript
async function loadImage(name) {
  const image = await import(`./images/${name}.png`);
  console.log(image.default); // URL to use in <img>
}
```

✅ **Summary Table:**

| Method                      | Use Case                | Notes                                  |
| --------------------------- | ----------------------- | -------------------------------------- |
| `React.lazy()` + `Suspense` | Lazy-load components    | Only default exports                   |
| `import()`                  | Any module dynamically  | Works anywhere, supports named exports |
| Conditional `import()`      | Load based on condition | Async/await required                   |
| Assets `import()`           | Load images, JSON, etc. | Returns a URL (for images)             |

<br>

### **What Redux Usually Involves**

* A **single global store**
* **Dispatching actions** to update state
* **Pure reducers** to compute new immutable state
* Often includes:

  * Action creators
  * Middleware (e.g., thunks)
  * Normalized state
  * Memoized selectors (Reselect)
  * Redux DevTools
  * React-Redux bindings

#### Other Helpful APIs:

* **createAsyncThunk** → simplifies async logic
* **createEntityAdapter** → manages normalized data
* **createListenerMiddleware** → side-effect handling
* **RTK Query** → Handles data fetching + caching + auto-generated hooks



```
A[Start] --> B[Install: @reduxjs/toolkit & react-redux]

B --> C[Create Store using configureStore()]
C --> D[Create Slice using createSlice()]
D --> E[Export Reducer & Actions]

E --> F[Add Slice Reducer to Store]
F --> G[Wrap App with <Provider store={store}>]

G --> H[Use useSelector() to Read State]
G --> I[Use useDispatch() to Dispatch Actions]

H --> J[UI Updates Automatically When State Changes]
```

<br>

### createSelector

Think of **`createSelector`** as a **smart helper that calculates derived data from Redux state and remembers the result** so it doesn’t redo work unnecessarily.

#### In super simple terms 🧠

> **`createSelector` helps you compute something from the store only when the input actually changes.**

<br>

#### The problem it solves

In Redux, you often do things like:

* Filter a list
* Count items
* Combine multiple pieces of state

If you do this **directly in a component**, it runs **every render**, even when the data hasn’t changed → wasteful.

<br>

#### What `createSelector` does

1. Takes **one or more input selectors** (small functions that read state)
2. Takes a **result function** (your calculation)
3. **Memoizes** the result (caches it)

 If inputs are the same, it returns the **cached result** instead of recalculating.


<br>

### Simple example

```js
// Redux state
state = {
  todos: [
    { id: 1, text: 'Learn Redux', completed: true },
    { id: 2, text: 'Learn RTK', completed: false }
  ]
}
```

<br>

#### ❌ Without `createSelector`

```js
const completedTodos = state.todos.filter(t => t.completed)
```

This runs **every time** the component renders.

<br>

#### ✅ With `createSelector`

```js
import { createSelector } from '@reduxjs/toolkit'

const selectTodos = state => state.todos

const selectCompletedTodos = createSelector(
  [selectTodos],
  (todos) => todos.filter(t => t.completed)
)
```

Now:

* Filtering runs **only when `state.todos` changes**
* Otherwise, Redux returns the **previous result**

<br>

#### When to use it

Use `createSelector` when:

* You do **filter / map / reduce**
* You compute **derived data**
* Logic is used in **multiple components**

Don’t bother when:

* You’re just reading a value (`state.user.name`)

<br>

#### `createSelector` syntax (core idea)

```js
createSelector(
  inputSelectors,
  resultFunction
)
```

That’s it. Only **two things**.

<br>

### Parameters explained (plain English)

#### 1. `inputSelectors`

* **Array of selector functions**
* Each selector:

  * Takes `state`
  * Returns a piece of state

```js
// Example:

const selectTodos = state => state.todos
const selectFilter = state => state.filter
```

You pass them as an array:

```js
[selectTodos, selectFilter]
```


#### 2. `resultFunction`

* Function that receives the **results of input selectors**
* Order matters (same order as input selectors)
* This is where your logic goes

Example:

```js
(todos, filter) => {
  return todos.filter(todo => todo.status === filter)
}
```
<br>

### Basic working example (step by step)

```js
// Redux state

state = {
  todos: [
    { id: 1, text: 'Redux', completed: true },
    { id: 2, text: 'RTK', completed: false }
  ]
}
```

#### Step 1: Create a normal selector

```js
const selectTodos = state => state.todos
```

#### Step 2: Create memoized selector

```js
const selectCompletedTodos = createSelector(
  [selectTodos],                // selector function
  (todos) => todos.filter(t => t.completed) // result fn
)
```

#### Step 3: Use it in a component

```js
import { useSelector } from 'react-redux'

const completedTodos = useSelector(selectCompletedTodos)
```
<br>

✅ Filtering runs **only when `state.todos` changes**

<br>

### Multiple input selectors (very common) example

```js
// State

state = {
  todos: [...],
  searchText: 'redux'
}
```

```js
// Selector

const selectTodos = state => state.todos
const selectSearchText = state => state.searchText

const selectFilteredTodos = createSelector(
  [selectTodos, selectSearchText],
  (todos, searchText) => {
    return todos.filter(todo =>
      todo.text.toLowerCase().includes(searchText.toLowerCase())
    )
  }
)
```

Order matters:

```js
[todos, searchText]
```

<br>

### You can also pass selectors directly (shortcut)

Instead of defining them separately:

```js
const selectCompletedTodos = createSelector(
  [(state) => state.todos],
  (todos) => todos.filter(t => t.completed)
)
```

Works the same 👍
(For large apps, named selectors are cleaner.)

<br>

### Important rules (remember these)

#### DO

* Put **only pure logic** in result function
* Use it for **derived data**

#### DON’T

* Mutate state inside selector
* Use random values / Date / Math.random
* Call APIs

<br>

### createSelector vs normal selector (quick compare)

| Normal selector   | createSelector               |
| ----------------- | ---------------------------- |
| Runs every render | Runs only when inputs change |
| No memoization    | Memoized                     |
| Simple reads      | Derived/computed data        |

<br>

#### Mental model (one line)

> **Input selectors extract data → result function computes → memoization avoids re-work**


<br>

> ### React Query, now officially known as TanStack Query

<br>

> ### RTK Query - React toolkit query

RTK Query is a powerful data fetching and caching tool. It is designed to simplify common cases for loading data in a web application, **eliminating the need to hand-write data fetching & caching logic yourself**.

RTK Query is a tool built into **Redux Toolkit**.

It separates **data fetching logic** from general **state management**, like React Query or Apollo.


**Key Benefits**

* Automatically handles **fetching, caching, re-fetching, and memoization**
* Generates **custom React hooks** for API calls
* Reduces need for manual `loading`, `error`, and `data` state management
* Minimizes duplicate network requests

<br>

**Steps in RTK Query**

<br>

<details>

**Step 1: Create an API Service**

Use `createApi` and `fetchBaseQuery` to define API endpoints.

```ts
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const pokemonApi = createApi({
  reducerPath: 'pokemonApi',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://pokeapi.co/api/v2/' }),
  endpoints: (builder) => ({
    getPokemonByName: builder.query({
      query: (name) => `pokemon/${name}`,
    }),
  }),
});

export const { useGetPokemonByNameQuery } = pokemonApi;
```

<br>

**Step 2: Add API to the Store**

Include the API **reducer** and **middleware** inside the Redux store.

```ts
import { configureStore } from '@reduxjs/toolkit';
import { pokemonApi } from './services/pokemon';
import { setupListeners } from '@reduxjs/toolkit/query';

export const store = configureStore({
  reducer: {
    [pokemonApi.reducerPath]: pokemonApi.reducer,
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(pokemonApi.middleware),
});

setupListeners(store.dispatch);
```

<br>

**Step 3: Wrap App with Provider**

```tsx
import { Provider } from 'react-redux';
import { store } from './store';

<Provider store={store}>
  <App />
</Provider>
```

<br>

**Step 4: Use API Hook in Components**

The hook automatically fetches and tracks request state.

```tsx
import { useGetPokemonByNameQuery } from './services/pokemon';

export default function App() {
  const { data, error, isLoading } = useGetPokemonByNameQuery('bulbasaur');

  return (
    <div>
      {error ? "Error" :
       isLoading ? "Loading..." :
       data ? <h3>{data.name}</h3> : null}
    </div>
  );
}
```

<br>

**Important Points**

| Feature             | Explanation                                                                     |
| ------------------- | ------------------------------------------------------------------------------- |
| `data`              | Response result                                                                 |
| `error`             | Any request error                                                               |
| `isLoading`         | First time loading                                                              |
| `isFetching`        | True when refetching                                                            |
| Auto de-duplication | Multiple components using same query share the same data; no duplicate requests |

</details>

<br>

> ### extraReducers

Used to **handle actions from outside this slice**, such as:

* Actions from another slice
* `createAsyncThunk` lifecycle actions
* Manually created actions

```js
extraReducers: (builder) => {
  builder.addCase(otherAction, (state, action) => { ... })
}
```

<br>

**Key Points**

* **Mutating syntax is safe** (because of Immer)
* Each reducer inside `reducers` **generates** an action creator
* `extraReducers` does **not** generate actions
* `name` determines action type prefix (`sliceName/actionName`)

<br>

**Example (Short)**

```js
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment(state) { state.value++ },
    decrement(state) { state.value-- },
    incrementByAmount(state, action) { state.value += action.payload },
  },
})
```

Generated action types:

```
counter/increment
counter/decrement
counter/incrementByAmount
```

<br>

> ### Below is the detailed example of RTK

Usage Example:

<details>

```js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: "http://localhost:3000" }),
  tagTypes: ["Tasks"],
  endpoints: (builder) => ({
    getTasks: builder.query({ // Query means caching for get api
      query: () => "/tasks",  // this is the end point
      transformResponse: (tasks) => tasks.reverse(), // these are additional function for response manipulation
      providesTags: ["Tasks"],  // these tags are added as marking, means when we want to call this api, utlize this tag
    }),
    addTask: builder.mutation({ // mutation means other than get api
      query: (task) => ({
        url: "/tasks",
        method: "POST",
        body: task,
      }),
      invalidatesTags: ["Tasks"],
      async onQueryStarted(task, { dispatch, queryFulfilled }) {
        const patchResult = dispatch(
          api.util.updateQueryData("getTasks", undefined, (draft) => {
            draft.unshift({ id: crypto.randomUUID(), ...task });
          }),
        );

        try {
          await queryFulfilled;
        } catch {
          patchResult.undo();
        }
      },
    }),
    updateTask: builder.mutation({
      query: ({ id, ...updatedTask }) => ({
        url: `/tasks/${id}`,
        method: "PATCH",
        body: updatedTask,
      }),
      invalidatesTags: ["Tasks"],
      async onQueryStarted(
        { id, ...updatedTask },
        { dispatch, queryFulfilled },
      ) {
        const patchResult = dispatch(
          api.util.updateQueryData("getTasks", undefined, (tasksList) => {
            const taskIndex = tasksList.findIndex((el) => el.id === id);
            tasksList[taskIndex] = { ...tasksList[taskIndex], ...updatedTask };
          }),
        );

        try {
          await queryFulfilled;
        } catch {
          patchResult.undo();
        }
      },
    }),
    deleteTask: builder.mutation({
      query: (id) => ({
        url: `/tasks/${id}`,
        method: "DELETE",
      }),
      invalidatesTags: ["Tasks"],
      async onQueryStarted(id, { dispatch, queryFulfilled }) {
        const patchResult = dispatch(
          api.util.updateQueryData("getTasks", undefined, (tasksList) => {
            const taskIndex = tasksList.findIndex((el) => el.id === id);
            tasksList.splice(taskIndex, 1);
          }),
        );

        try {
          await queryFulfilled;
        } catch {
          patchResult.undo();
        }
      },
    }),
  }),
});

export const {
  useGetTasksQuery,
  useAddTaskMutation,
  useUpdateTaskMutation,
  useDeleteTaskMutation,
} = api;  // these are the methods exports for api call
```

<br>

Below is consuming the query

```js
import {
  useAddTaskMutation,
  useDeleteTaskMutation,
  useGetTasksQuery,
  useUpdateTaskMutation,
} from "./apiSlice";

export default function Home() {
  const [newTask, setNewTask] = useState("");

  // Below is the usgae of query hooks
  const { data: tasksList, isError, isLoading, error } = useGetTasksQuery();
  const [addTask] = useAddTaskMutation();
  const [updateTask] = useUpdateTaskMutation();
  const [deleteTask] = useDeleteTaskMutation();

  return (
    <div>
      <div >
        <div >
          <h4 className="ml-3 text-lg font-semibold">My Tasks</h4>
        </div>
        <form
          onSubmit={(e) => {
            e.preventDefault();
            const task = {
              value: newTask,
              completed: false,
            };
            addTask(task);
            setNewTask("");
          }}
        >
          <input
            type="text"
            placeholder="Add a new task"
            onChange={(e) => setNewTask(e.target.value)}
            value={newTask}
            required
          />
          <button className="text-indigo-400">Add</button>
        </form>
        <div className="tasks-container overflow-auto">
          {isLoading ? (
            <p className="text-center">Loading...</p>
          ) : isError ? (
            <p className="text-center">
              {error.error || "Something went wrong"}
            </p>
          ) : (
            tasksList.map((task) => (
              <TaskItem
                key={task.id}
                task={task}
                updateTask={updateTask}
                deleteTask={deleteTask}
              />
            ))
          )}
        </div>
      </div>
      <Link to="contact" className="absolute text-gray-800 hover:text-gray-400">
        Contact
      </Link>
    </div>
  );
}
```

</details>

<br>

> ### useParams VS useLocation


#### ✅ `useParams()`: Extract **Route Parameters**

Use it to get values from **dynamic segments** of the route path like `/user/:id` or `/post/:slug`.

##### Example:

If your route is defined as:

```tsx
<Route path="/user/:id" element={<UserDetails />} />
```

Then in `UserDetails.tsx`:

```tsx
import { useParams } from "react-router-dom";

const UserDetails = () => {
  const { id } = useParams();

  return <div>User ID: {id}</div>;
};
```


#### ✅ `useLocation()`: Get **full path**, **query params**, **hash**, etc.

Use this to access:

* `pathname`: e.g., `/user/123`
* `search`: e.g., `?page=2&sort=desc`
* `hash`: e.g., `#top`

##### Example:

```tsx
import { useLocation } from "react-router-dom";

const MyComponent = () => {
  const location = useLocation();

  console.log(location.pathname); // "/user/123"
  console.log(location.search);   // "?tab=profile"
  console.log(location.hash);     // "#settings"

  return <div>URL: {location.pathname + location.search}</div>;
};
```

#### 🤔 When to Use Which?

| Task                              | Use                              |
| --------------------------------- | -------------------------------- |
| Get `:id` from `/user/:id`        | `useParams()`                    |
| Get query params like `?page=1`   | `useLocation()`                  |
| Detect route changes              | `useLocation()`                  |
| Build breadcrumb/navigation logic | `useLocation()` or `useParams()` |
| React to any URL change           | `useLocation()` in `useEffect`   |

<br>


> ### What is the difference between npx and npm?

### **`npx` vs `npm` – What's the Difference?**  

#### `npm` (Node Package Manager)
`npm` is used to **install, manage, and run packages** globally or locally in a project.

✅ **Key Features of `npm`:**  
- Installs dependencies (`node_modules/` folder).  
- Adds dependencies to `package.json`.  
- Runs installed packages using `npx` or `scripts` in `package.json`.

#### `npx` (Node Package eXecute)
`npx` is used to **run Node.js packages without installing them globally**.

✅ **Key Features of `npx`:**  
- Runs CLI tools **without installing** them permanently.  
- Uses the locally installed version if available.  
- Ensures correct package versions are executed.

#### When to Use What?
✅ **Use `npm`** when:
- Installing dependencies (`npm install react`).  
- Running scripts (`npm run dev`).  
- Managing project dependencies in `package.json`.  

✅ **Use `npx`** when:
- Running one-time CLI commands (`npx create-react-app`).  
- Avoiding global package installations (`npx eslint .`).  
- Ensuring the correct version of a package runs.  

<br>


> ### How to detect 'click' outside React component?

#### Approach: Using `useRef` & `useEffect`

<details>

```jsx
import { useEffect, useRef } from "react";

function OutsideClickDetector({ onClose }) {
  const wrapperRef = useRef(null);

  useEffect(() => {
    function handleClickOutside(event) {
      if (wrapperRef.current && !wrapperRef.current.contains(event.target)) {
        onClose(); // Trigger the close action
      }
    }

    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, [onClose]);

  return (
    <div ref={wrapperRef} className="p-4 border rounded">
      Click outside me to close
    </div>
  );
}

export default function App() {
  return (
    <OutsideClickDetector onClose={() => alert("Clicked outside!")} />
  );
}
```

</details>

<br>

#### Alternative: Using a Custom Hook
You can create a reusable **`useClickOutside`** hook.

<details>

```jsx
import { useEffect, useRef } from "react";

function useClickOutside(ref, callback) {
  useEffect(() => {
    function handleClickOutside(event) {
      if (ref.current && !ref.current.contains(event.target)) {
        callback();
      }
    }

    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
  }, [callback]);
}

export default function App() {
  const ref = useRef(null);
  useClickOutside(ref, () => alert("Clicked outside!"));

  return <div ref={ref} className="p-4 border rounded">Click outside me</div>;
}
```

</details>

<br>

> ### Children types
React can render `children` from most types. In most cases it's either an `array` or a `string`.

#### String
```html
<div>Hello World!</div>
```
#### Array

```jsx
<div>{["Hello ", <span>World</span>, "!"]}</div>
```

<br>

> ### Array as children
Providing an array as `children` is a very common. It's how lists are drawn in React.

We use `map()` to create an array of React Elements for every value in the array.

```jsx
<ul>
  {["first", "second"].map((item) => (
    <li>{item}</li>
  ))}
</ul>
```

That's equivalent to providing a literal `array`.

```jsx
<ul>{[<li>first</li>, <li>second</li>]}</ul>
```
<br>

> ### What does eject do in create react app?
The Create React App documentation characterizes this script as a “one-way operation” and warns that “once you eject, you can’t go back!” Create React App comes with an excellent configuration that helps you build your React app with the best practices in mind to optimize it.

However, we may have to customize the pre-built react-scripts with additional configurations in some advanced scenarios. The eject script gives you full control over the React app configuration. For example, you can customize the webpack or Babel configuration according to a specific need by ejecting the React app.

Running the eject script will remove the single build dependency from your project. That means it will copy the configuration files and the transitive dependencies (e.g., webpack, Babel, etc.) as dependencies in the package.json file. If you do that, you’ll have to ensure that the dependencies are installed before building your project.

After running the eject command, it won’t be possible to run it again, because all scripts will be available except the eject one. Use this command only if you need to. Otherwise, stick with the default configuration. It’s better, anyway.

<br>

> ### Rendering in react

Video - https://www.youtube.com/watch?v=VPtL6dU0YXc

- Rendering is React’s process of describing a `user interface` `based` on the application’s `current state and props`. 
- The `initial render` in a React app is the `first render` when the application starts up, while `re-rendering` occurs when there is a `change in the state` to figure out which parts of the UI need an update.


The rendering process can be divided into the `Render and Commit phases`.

All the `DOM logical part` is handled in `render phase` while `real dom creation/updation` happens in `commit phase`. In `commit phase` `changes` are done by the `react DOM package`

#### 1. Initial rendering - first time when react gets loaded in browser

![alt text](image-31.png)

#### 2. Re-rendering - When there is any state update

![alt text](image-32.png)


**Note:** Keep in mind sometimes there is render phase is there but commit phase because, sometime unnecessary rerendering happens and react comes to know that there is not changes, then render pase is completed but no commit phase is done.

- React runs useEffect callbacks after the commit.
- Handles side effects such as API calls, subscriptions, and timers.

<br>

> ### Initailly we have created the contextapi as store in the project, but as project gets bigger we need to add the redux toolkit. How you gonna transition context to redux 

This is a very good senior-level React architecture question. In a real enterprise application, I would **migrate from Context API to Redux Toolkit incrementally rather than replacing the entire Context API at once.**

**Incremental migration strategy**

1. **Audit existing Context store**

   Identify state ownership and dependencies.
2. **Introduce Redux Toolkit**

   Configure store and feature slices.
3. **Run both providers**

   Context and Redux coexist.
4. **Migrate feature by feature**

   Authentication → Cart → Other global features.
5. **Validate and clean up**

   Remove old Context state and unused providers.

**Important challenges during migration**

| Challenge                             | Solution                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------ |
| Existing components depend on Context | Migrate consumers incrementally.                                         |
| Duplicate state in Context and Redux  | Establish one source of truth for each state domain.                     |
| Application breaks during migration   | Use feature-level testing and gradual rollout.                           |
| Components re-render unnecessarily    | Use selective `useSelector` subscriptions and memoized selectors.        |
| Existing API logic is in Context      | Move async operations into Redux thunks or RTK Query, where appropriate. |



<br>
<br>

> ### what are the hooks which can be used in performance optimization

| Hook               | Purpose                                    | When to use                             |
| ------------------ | ------------------------------------------ | --------------------------------------- |
| `useMemo`          | Memoizes calculated values                 | Avoid expensive recalculations          |
| `useCallback`      | Memoizes function references               | Avoid unnecessary child re-renders      |
| `useTransition`    | Marks updates as non-urgent                | Keep UI responsive                      |
| `useDeferredValue` | Defers updating a value                    | Optimize expensive search/filtering     |
| `useRef`           | Stores mutable values without re-rendering | Store values without triggering renders |

Let's understand each with simple examples.

#### **2. useMemo**

It caches the result of an expensive calculation and recalculates only when dependencies change.

```js
const expensiveValue = useMemo(() => {
  console.log("Calculating...");
  return numbers.reduce((a, b) => a + b, 0);
}, [numbers]);
```

**Benefit:** Avoids unnecessary recalculation on every render.

#### **3. useCallback**

It `caches a function reference` between renders unless dependencies change.

```js
const handleClick = useCallback(() => {
  console.log("Button clicked");
}, []);
```

**Benefit:** Useful when passing callbacks to memoized child components.

#### **4. useTransition**

It allows us to mark certain state updates as non-urgent so urgent UI updates remain responsive.

```js
const [isPending, startTransition] = useTransition();

function handleChange(e) {
  const value = e.target.value;

  startTransition(() => {
    setSearch(value);
  });
}
```

**Benefit:** Keeps the UI responsive during expensive rendering.

#### **5. useDeferredValue**

It delays updating a value when React is busy with more urgent updates.

```js
const [search, setSearch] = useState("");

const deferredSearch = useDeferredValue(search);

const filteredUsers = useMemo(() => {
  return users.filter(user =>
    user.name.includes(deferredSearch)
  );
}, [users, deferredSearch]);
```

**Benefit:** Keeps typing responsive while expensive filtering catches up.

#### **6. useRef**

It stores a mutable value without triggering a component re-render when the value changes.

```js
const renderCount = useRef(0);

renderCount.current++;

console.log(renderCount.current);
```

**Benefit:** Useful for storing timers, previous values, DOM references, and mutable data without causing re-renders.

<br>

> ### Can we implement useCallback using useMemo?

```js
// useCallback
const handleClick = useCallback(() => {
  console.log("Hello");
}, []);

// Equivalent using useMemo
const handleClick = useMemo(() => {
  return () => {
    console.log("Hello");
  };
}, []);
```

<br>

> ### `useMemo` and `useCallback`  memoize what ?

The main difference is:
- useMemo memoizes a `value` (result of a calculation).
- useCallback memoizes a `function reference` (the function itself).

**Note:** `useMemo` caches the result returned by its callback. For `primitive` values, it preserves the `value`; for `objects and arrays`, it `preserves the reference` to the cached object or array.


<br>

> ### where is memoized value is storing

React stores the memoized value **internally in the Fiber node of the component**.

More specifically:

1. Every component instance has its own Fiber node.
2. React maintains a linked list of Hooks associated with that Fiber node.
3. For `useMemo`, React stores the following internally:

```js
{
  memoizedState: [
    calculatedValue,
    dependencies
  ]
}
```

For example:

```js
const result = useMemo(() => 10 + 20, []);
```

Conceptually, React stores:

```js
memoizedState = [30, []];
```

**Important interview points:**

- Stored in React's internal memory, not browser localStorage or sessionStorage.
- Each component instance has its own Hook state.
- React checks dependencies before reusing the cached value.
- React may discard the cache in certain situations; it is a performance optimization, not a guarantee of permanent storage.


<br>

> ### how trackdown and fix the react screen that progressively slower as longer user uses it, what specific signal you look for it to confirm the root cause

When a React application becomes progressively slower the longer a user interacts with it, I would primarily investigate **memory leaks, unnecessary re-renders, accumulated event listeners, and growing DOM/component trees**.


**The first signals I would look for:**

| Signal                                | What it could indicate                                  |
| ------------------------------------- | ------------------------------------------------------- |
| JavaScript heap keeps increasing      | Memory leak                                             |
| DOM node count keeps increasing       | Components/elements not being cleaned up                |
| Event listeners keep increasing       | Missing event listener cleanup                          |
| Same components render repeatedly     | Unnecessary re-renders                                  |
| Long tasks on the main thread         | Expensive JavaScript execution                          |
| Increasing API requests               | Duplicate effects or subscriptions  - AbortController                    |
| Performance degrades after navigation | Uncleaned subscriptions, timers, or retained components |

#### **2. Tools I would use**

**Chrome DevTools – Performance**

To identify long tasks, scripting time, rendering bottlenecks, and repeated expensive operations.

**Chrome DevTools – Memory**

To compare heap snapshots, identify retained objects, detached DOM nodes, and memory leaks.

**React DevTools – Profiler**

To identify which components are rendering frequently and how much time they spend rendering.

#### **3. How I would confirm a memory leak**

**Step 1: Take a baseline heap snapshot.**

- Open Chrome DevTools.
- Go to Memory.
- Select Heap Snapshot.
- Take the first snapshot.

**Step 2: Perform repeated interactions.**

For example, navigate between pages 20 times, open and close modals, and switch tabs.

**Step 3: Force garbage collection.**

Click the garbage collection icon in the Memory panel.

**Step 4: Take another heap snapshot.**

Compare the two snapshots using the Comparison view.

Important signal

If memory keeps increasing even after garbage collection, and the same types of objects remain retained, I would suspect a memory leak.

I would specifically inspect:

- Detached DOM trees.
- Increasing numbers of event listeners.
- Growing arrays and objects.
- Retained closures.
- Objects that should have been released after component unmounting.

Chrome's Heap Snapshot Comparison and Retainers views help identify which references are keeping objects alive.

#### **5. How to identify the exact root cause**

This is the most important part of the interview question.

I wouldn't just say that I found a memory leak because the heap increased. I would correlate multiple signals.

| Observation                           | Likely root cause                        | How to confirm           |
| ------------------------------------- | ---------------------------------------- | ------------------------ |
| Heap increases after every navigation | Memory leak                              | Heap snapshot comparison |
| DOM nodes continuously increase       | Detached DOM / DOM leak                  | Memory panel             |
| Event listener count increases        | Missing cleanup                          | Performance Monitor      |
| Same component renders multiple times | Unnecessary re-renders                   | React Profiler           |
| CPU usage stays high                  | Expensive JS execution                   | Performance flame chart  |
| Repeated API calls                    | Duplicate effects/subscriptions          | Network panel            |
| Frequent GC pauses                    | Excessive allocations or retained memory | Memory timeline          |

<br>
<br>

> ### What is React Fiber and how does it differ from the old reconciliation algorithm?

It comes with react 16

So React Fiber is basically the new brain behind how React updates the screen

- Old React had a `stackbased rendering engine`.
- It had big problem.The problem was it couldn't pause once rendering started. 
- UI had to finish all at once
- If updates took long -> App felt frozen

Analogy
- You are reading a book
- someone asks a question
- You must finish the chapter before responding


#### Now React fiber alogorithm - It is interruptible
- Breaks rendering into chunks
- We can pause, resume or cancel work
- Prioritizes urgent task (like user clicks)

Analogy
- You are reading a book 
- Someone ask you something important question
- you can bookmark your place, then answer it, then continue it from bookmark


Key benefits of fibre
- Priority based updates
- Concurrent rendering
- Supports suspense and lazy loading

<br>

> ### What are fibre node and fibre tree

A **Fiber Node** represents an individual unit of work (usually corresponding to a React element/component), while a **Fiber Tree** is a tree-like structure made up of these Fiber Nodes.

#### **1. What is a React Fiber Node?**

A Fiber Node is a JavaScript object that stores information about a particular component or element in the React application.

For example:

```js
function App() {
  return (
    <div>
      <h1>Hello React</h1>
      <p>Welcome</p>
    </div>
  );
}
```

React internally creates Fiber Nodes representing:

- App component
- div element
- h1 element
- Hello React text
- p element
- Welcome text

A simplified Fiber Node looks something like this:

```js
const fiberNode = {
  type: "div",

  key: null,

  stateNode: null,

  child: null,
  sibling: null,
  return: null,

  pendingProps: {},
  memoizedProps: {},
  memoizedState: null,

  alternate: null,

  flags: 0,
  lanes: 0
};
```

#### **2. What is a Fiber Tree?**

A Fiber Tree is a collection of Fiber Nodes connected together in a tree structure.

Consider this React component:

```js
function App() {
  return (
    <div>
      <Header />
      <Main />
      <Footer />
    </div>
  );
}
```

Its simplified Fiber Tree looks like this:

```
         App
          |
         div
          |
Header-- Main --- Footer
```


React doesn't necessarily store the tree as traditional nested JavaScript objects.

Instead, it uses three important pointers:

- `child`: Points to the first child.
- `sibling`: Points to the next sibling.
- `return`: Points to the parent.

For example:

```
         App
          |
         div
          |
        Header ----> Main ----> Footer
```

Here:

- `div.child` points to Header.
- `Header.sibling` points to Main.
- `Main.sibling` points to Footer.
- `Header.return` points to div.

This structure helps React traverse the Fiber Tree.

## **3. What are Current Fiber Tree and Work-In-Progress Fiber Tree?**

This is one of the most important concepts in React Fiber.

React maintains two versions of the Fiber Tree:

**Current Fiber Tree**

Committed

Represents the currently committed UI.

**App**

Header

Main

alternate pointers / tree switching

**Work-In-Progress Tree**

Being prepared

React builds this tree while processing updates.

**App**

Header

Updated Main

**How does it work?**

Suppose you have:

```
function App() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

When you click a button that updates the count:

1. React schedules a state update.
2. React creates or reuses Fiber Nodes to build the Work-In-Progress Tree.
3. React processes components and calculates what has changed.
4. React completes the render work.
5. React commits the necessary changes to the DOM.
6. The Work-In-Progress Tree becomes the Current Tree.

The `alternate` property connects corresponding Fiber Nodes between the two trees.

For example:

```
currentFiber.alternate = workInProgressFiber;
```

And vice versa:

```
workInProgressFiber.alternate = currentFiber;
```

React uses this mechanism to reuse Fiber Nodes instead of recreating the entire tree from scratch.

<br>

> ### How does React determine when to re-render a component?
- Its state or props change
- Its parent component re-renders, unless its memoized

<br>

> ### what are some real use cases of suspense beyond lazy loading?


**Suspense allows you to declaratively handle components that are not ready to render yet.** Instead of manually managing loading states for every component, you define a fallback UI that React displays while the component is waiting for something.


#### **1. Data fetching (API calls)**

**Without Suspense:**

```js
import { useEffect, useState } from "react";

function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("/api/user")
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return <p>Loading user...</p>;
  }

  return <h2>{user.name}</h2>;
}
```

**With Suspense:**

```js
import { Suspense } from "react";

function App() {
  return (
    <Suspense fallback={<p>Loading user...</p>}>
      <UserProfile />
    </Suspense>
  );
}
```

Here, `UserProfile` must use a Suspense-compatible data-fetching mechanism.

**Important:** Normal `fetch()` inside `useEffect()` does not automatically trigger Suspense. You need a Suspense-enabled data source, framework, or Promise-based integration.


#### **2. Preventing UI replacement during transitions**

This is an interesting use case involving `useTransition`.

Imagine you have a dashboard with two tabs:

- Overview
- Analytics

When a user clicks Analytics, the new content takes some time to load.

Without a transition, the existing content might be replaced by a Suspense fallback.

You can use `useTransition` to prevent the already visible content from disappearing immediately.

```js
import { Suspense, useState, useTransition } from "react";

function Dashboard() {
  const [tab, setTab] = useState("overview");
  const [isPending, startTransition] = useTransition();

  function handleTabChange(nextTab) {
    startTransition(() => {
      setTab(nextTab);
    });
  }

  return (
    <>
      <button onClick={() => handleTabChange("overview")}>
        Overview
      </button>

      <button onClick={() => handleTabChange("analytics")}>
        Analytics
      </button>

      {isPending && <p>Updating...</p>}

      <Suspense fallback={<p>Loading content...</p>}>
        {tab === "overview" ? (
          <Overview />
        ) : (
          <Analytics />
        )}
      </Suspense>
    </>
  );
}
```
