> ### Lifecycle methods
- These are `functions` that execute at `specific stages of test execution`.
- They help us prepare the `testing environment` before running tests and `clean up resources` after tests finish.

1. **Global Setup**

   * `beforeAll()` → runs **once before all tests start**
   * Good for creating DB connections, test server, mock data, etc.

2. **Test-level Setup**

   * `beforeEach()` → runs **before every individual test**
   * Good for resetting variables, re-rendering components, cleaning state

3. **Test-level Teardown**

   * `afterEach()` → runs **after every test**
   * Good for cleanup, clearing mocks, timers, DOM cleanup

4. **Global Teardown**

   * `afterAll()` → runs **once after all tests are completed**
   * Good for closing DB connections, shutting down servers, clearing caches


**Test Execution**

   * `test()` or `it()` blocks run your actual test logic

```js
describe("User Testing", () => {
  beforeAll(() => console.log("beforeAll"));

  beforeEach(() => console.log("beforeEach"));

  afterEach(() => console.log("afterEach"));

  afterAll(() => console.log("afterAll"));

  test("Test 1", () => {
    console.log("Test 1");
  });

  test("Test 2", () => {
    console.log("Test 2");
  });
});
```

```
beforeAll() — runs once
beforeEach() — runs before Test 1
Test 1 — executes
afterEach() — runs after Test 1
beforeEach() — runs before Test 2
Test 2 — executes
afterEach() — runs after Test 2
afterAll() — runs once
```

<br>

> ### Matchers (Expect API)

**Matchers** are methods **compare actual output with expected output** 

```js
expect(value).toBe(expectedValue);
```
<br>

* Common matchers:
  `toBe`, `toEqual`, `toContain`, `toHaveLength`, `toBeTruthy`, `toBeFalsy`
* Asynchronous matchers: `resolves`, `rejects`, `.toThrow`

<br>

> ### Types of Jest Matchers

### 1. Equality Matchers

| Matcher     | Description             | Notes                      |
| ----------- | ----------------------- | -------------------------- |
| `toBe()`    | Strict equality (`===`) | Best for primitive values  |
| `toEqual()` | Deep equality           | Best for objects / arrays  |
| `not`       | Negation                | Used as `.not.toBe()` etc. |

<br>

**Example**

```js
expect(10).toBe(10);            // passes
expect({a:1}).toEqual({a:1});   // passes
expect(5).not.toBe(6);          // passes
```
<br>

#### Difference: `toBe` vs `toEqual`**

| toBe                                | toEqual                     |
| ----------------------------------- | --------------------------- |
| Uses reference check                | Compares values recursively |
| Fails for objects even if identical | Works for objects/arrays    |

```js
expect({}).toBe({});     // fails
expect({}).toEqual({});  // passes
```

<br>

### 2. Truthiness Matchers

| Matcher           | Meaning                    |
| ----------------- | -------------------------- |
| `toBeTruthy()`    | Value evaluates to `true`  |
| `toBeFalsy()`     | Value evaluates to `false` |
| `toBeNull()`      | Checks `null`              |
| `toBeUndefined()` | Checks `undefined`         |
| `toBeDefined()`   | Opposite of undefined      |
| `toBeNaN()`       | Value is NaN               |

<br>

Example:
```js
expect(true).toBeTruthy();
expect(0).toBeFalsy();
expect(null).toBeNull();
expect(undefined).toBeUndefined();
expect(NaN).toBeNaN();
```

<br>

### 3. Number & Comparison Matchers**

| Matcher                    | Meaning                   |
| -------------------------- | ------------------------- |
| `toBeGreaterThan()`        | >                         |
| `toBeGreaterThanOrEqual()` | >=                        |
| `toBeLessThan()`           | <                         |
| `toBeLessThanOrEqual()`    | <=                        |
| `toBeCloseTo()`            | Floating-point comparison |

<br>

Example:
```js
expect(10).toBeGreaterThan(5);
expect(9.99).toBeCloseTo(10, 1); // avoids float precision issues
```

<br>

### 4. Regex Matchers

| Matcher     | Meaning               |
| ----------- | --------------------- |
| `toMatch()` | Regex or string match |

Example:
```js
expect("Hello World").toMatch(/World/);
expect("abc123").toMatch("[0-9]+");
```

<br>

### 5. Array & Iterable Matchers

| Matcher            | Meaning                           |
| ------------------ | --------------------------------- |
| `toContain()`      | Array/string contains item        |
| `toContainEqual()` | Contains object with equal values |

Example:
```js
expect([1,2,3]).toContain(2);

expect([{id:1}, {id:2}]).toContainEqual({id:1});
```

<br>

### 6. Object Matchers

| Matcher            | Meaning        |
| ------------------ | -------------- |
| `toHaveProperty()` | Object has key |
| `toMatchObject()`  | Partial match  |

Example:
```js
const obj = {name:"John", age:30};

expect(obj).toHaveProperty("age");
expect(obj).toMatchObject({name:"John"}); // partial
```

<br>

### 7. Exception Matchers

| Matcher          | Meaning                |
| ---------------- | ---------------------- |
| `toThrow()`      | Function throws error  |
| `toThrowError()` | Same but more specific |

Example:
```js
function err() { throw new Error("failed"); }

expect(err).toThrow();
expect(err).toThrow("failed");
```

<br>

### 8. Mock & Spy Matchers

| Matcher                   | Meaning               |
| ------------------------- | --------------------- |
| `toHaveBeenCalled()`      | Function was called   |
| `toHaveBeenCalledTimes()` | Called n times        |
| `toHaveBeenCalledWith()`  | Called with arguments |
| `toHaveReturned()`        | Returned successfully |

Example:
```js
const fn = jest.fn();
fn("A");

expect(fn).toHaveBeenCalled();
expect(fn).toHaveBeenCalledWith("A");
expect(fn).toHaveBeenCalledTimes(1);
```

<br>

### 9. Async / Promise Matchers

| Matcher    | Meaning          |
| ---------- | ---------------- |
| `resolves` | Promise resolves |
| `rejects`  | Promise rejects  |

Example:
```js
await expect(Promise.resolve("ok")).resolves.toBe("ok");
await expect(Promise.reject("err")).rejects.toBe("err");
```

<br>

> ### Testing Async Code

* Testing promises
* Testing async/await
* Using `done()` callback when required

<br>

**4 Main Ways to Test Async Code in Jest**

| Technique                  | When to Use                      | Syntax                     |
| -------------------------- | -------------------------------- | -------------------------- |
| Return a Promise           | async function returns a promise | `return promise`           |
| Use `async/await`          | Modern & recommended             | `await fn()`               |
| Use `.resolves / .rejects` | For clean promise assertion      | `expect(promise).resolves` |

<br>

**1. Using async/await (best approach)**

```js
function fetchData() {
  return Promise.resolve("success");
}

test("fetches data with async/await", async () => {
  const data = await fetchData();
  expect(data).toBe("success");
});
```

<br>

**2. Testing Rejections Using `async/await + try/catch`**

```js
test("error using async/await", async () => {
  try {
    await fetchError();
  } catch (err) {
    expect(err).toBe("error");
  }
});
```

<br>

**3. Using `.resolves` and `.rejects` (cleanest syntax)**

```js
test("promise resolves", () => {
  return expect(fetchData()).resolves.toBe("success");
});

test("promise rejects", () => {
  return expect(fetchError()).rejects.toBe("error");
});
```
<br>

**4. Testing Async API Calls (Mocking Fetch or Axios)**

```js
import axios from "axios";

jest.mock("axios");

test("mock axios fetch", async () => {
  axios.get.mockResolvedValue({ data: { name: "John" } });

  const response = await axios.get("/user");
  expect(response.data.name).toBe("John");
});
```

<br>

> ### Mocking

* Function mocks: `jest.fn()`
* Mocking modules: `jest.mock()`
* Mock implementation and mock return values
* Spies: `jest.spyOn()`
* Resetting and clearing mocks


**Mocking** in Jest means **replacing real functions, modules, APIs, timers** so you can **test behavior without relying on real external dependencies**.


Example real-world use cases:

* Mock API calls (Axios, fetch)
* Mock DB services
* Mock timers like `setTimeout`
* Mock utility/helper function
* Mock random values like `Math.random()`

<br>

### Types of Mocking in Jest

| Type           | Meaning                       | Example                     |
| -------------- | ----------------------------- | --------------------------- |
| Manual Mock    | Custom mock implementation    | `/__mocks__/module.js`      |
| Automatic Mock | Jest auto-mocks module        | `jest.mock("module")`       |
| Function Mock  | Fake a single function        | `jest.fn()`                 |
| Spy            | Track original function calls | `jest.spyOn(obj, "method")` |
| Timer Mock     | Fake timers                   | `jest.useFakeTimers()`      |

<br>

**Function Mock using `jest.fn()`**

```js
const mockFn = jest.fn();
mockFn('Hello');

expect(mockFn).toHaveBeenCalled();
expect(mockFn).toHaveBeenCalledWith('Hello');
```

With custom return:

```js
mockFn.mockReturnValue(10);
expect(mockFn()).toBe(10);
```

Async return:

```js
mockFn.mockResolvedValue("done");
await expect(mockFn()).resolves.toBe("done");
```

<br>

**Mocking an imported module**

```js
import axios from "axios";
jest.mock("axios");

test("mock axios", async () => {
  axios.get.mockResolvedValue({ data: { name: "John" } });

  const res = await axios.get("/users");
  expect(res.data.name).toBe("John");
});
```
<br>

**Spy on an existing method**

```js
const user = {
  getName: () => "Alice"
};

test("spy test", () => {
  const spy = jest.spyOn(user, "getName").mockReturnValue("Bob");

  expect(user.getName()).toBe("Bob");
  expect(spy).toHaveBeenCalled();

  spy.mockRestore(); // back to original
});
```

<br>

> ### Testing requirement	and Suitable tool

Test JavaScript functions ->	Jest

Test React components ->	Jest + React Testing Library

Jest is best for unit testing, not for component testing. If we want both then we can use the JEST + RTL





### **1. Unit testing**

**Unit testing means testing the smallest individual piece of code independently.**

A unit can be:

- A JavaScript function.
- A utility function.
- A custom hook (depending on its dependencies and test setup).
- A reducer.
- A validation function.

The main purpose is to verify whether an individual piece of logic works correctly.

### **Example: Testing a discount calculation function**

Suppose you have this function:

```js
// discount.js

export const calculateDiscount = (price, discount) => {
  return price - (price * discount) / 100;
};
```

Now let's write a unit test using Jest.

```js
// discount.test.js

import { calculateDiscount } from "./discount";

test("should calculate product discount", () => {
  const result = calculateDiscount(1000, 20);

  expect(result).toBe(800);
});
```

<br>

### 2. Component testing

**Component testing means testing an individual UI component to verify that it renders correctly and behaves as expected.**

Suppose we have this React component:

```js
// ProductCard.jsx

function ProductCard({ product, onAddToCart }) {
  return (
    <div>
      <h2>{product.name}</h2>
      <p>₹{product.price}</p>

      <button onClick={() => onAddToCart(product)}>
        Add to Cart
      </button>
    </div>
  );
}

export default ProductCard;
```

Now let's test this component using React Testing Library and Jest.

```js
// ProductCard.test.jsx

import { render, screen, fireEvent } from "@testing-library/react";
import ProductCard from "./ProductCard";

test("should render product details", () => {
  const product = {
    name: "Laptop",
    price: 50000
  };

  render(<ProductCard product={product} />);

  expect(screen.getByText("Laptop")).toBeInTheDocument();
  expect(screen.getByText("₹50000")).toBeInTheDocument();
});

test("should call add to cart when clicked", () => {
  const mockAddToCart = jest.fn();

  const product = {
    name: "Laptop",
    price: 50000
  };

  render(
    <ProductCard
      product={product}
      onAddToCart={mockAddToCart}
    />
  );

  fireEvent.click(screen.getByText("Add to Cart"));

  expect(mockAddToCart).toHaveBeenCalledWith(product);
});
```

**What are we testing here?**

We're checking:

1. Does the component render correctly?
2. Does the product name appear?
3. Does the product price appear?
4. Does clicking the button trigger the correct callback?

<br>

### 3. Integration testing

**Integration testing means testing whether multiple components, functions, or modules work correctly together.**

Now imagine a user performs these actions:

1. Opens the product listing.
2. Clicks Add to Cart.
3. Product gets added to the cart store.
4. Cart count increases.
5. Cart component displays the selected product.
6. Total price gets updated.

<br>

> ### Why do we need Jest if React Testing Library can perform unit and component testing

React Testing Library and Jest serve different purposes. RTL provides utilities to render React components, query DOM elements, and simulate user interactions. However, it doesn't provide its own complete test execution environment

- Jest = Testing infrastructure.
- RTL = React component testing utilities.Render React components, Find elements in the DOM, Simulate user interactions

```js
import { render, screen } from "@testing-library/react";

test("should render username", () => {
  render(<Greeting name="Pradeep" />);

  expect(
    screen.getByText("Pradeep")
  ).toBeInTheDocument();
});
```

Here, RTL provides `render()` and `screen`.

But notice these functions:
- `test()`
- `expect()`
These are provided by the testing framework (Jest in this example), not RTL.

**Basically unit test we can use the Jest and component Jest + RTL**


<br>

> ### Testing Components (if using React)

* Using React Testing Library (`@testing-library/react`) with Jest

  * Render and query DOM
  * Fire events (`fireEvent`, `userEvent`)
  * Assertions on UI and accessibility

`@testing-library/react` focuses on testing **how users interact** with your UI rather than implementation details. It encourages **testing UI behavior, accessibility, and real DOM interactions** — not internals.

<br>

**Common Query Methods**

| RTL Method    | Purpose                                     |
| ------------- | ------------------------------------------- |
| `getBy...`    | Find immediately, throws error if not found |
| `queryBy...`  | Returns null instead of throwing            |
| `findBy...`   | Async wait until element appears            |
| `getAllBy...` | Returns multiple elements                   |

Prefer **role-based queries**:

* `getByRole("button")`
* `getByLabelText("Name")`
* `getByPlaceholderText("Search...")`
* `getByText("Login")`

<br>

### Basic Testing Example

```jsx
// Component
const Greeting = ({ name }) => <h1>Hello {name}</h1>;
export default Greeting;
```

```js
// Test
import { render, screen } from "@testing-library/react";
import Greeting from "./Greeting";

test("renders greeting", () => {
  render(<Greeting name="Pradeep" />);
  expect(screen.getByText("Hello Pradeep")).toBeInTheDocument();
});
```

<br>

### Testing User Interaction

```jsx
// Component
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return (
    <>
      <h2>Count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </>
  );
}
```


```js
// Test
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increments counter on click", async () => {
  render(<Counter />);
  
  const button = screen.getByRole("button", { name: /increment/i });

  await userEvent.click(button);

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

<br>

### Testing Async Behaviour (API calls / Loaders)

```jsx
// Component example
import { useEffect, useState } from "react";

export default function UserProfile() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    setTimeout(() => setUser({ name: "John" }), 500);
  }, []);

  return <div>{user ? user.name : "Loading..."}</div>;
}
```


```js
// Test
import { render, screen } from "@testing-library/react";

import UserProfile from "./UserProfile";

test("loads and displays user", async () => {
  render(<UserProfile />);

  expect(screen.getByText("Loading...")).toBeInTheDocument();

  const name = await screen.findByText("John");
  expect(name).toBeInTheDocument();
});
```

👉 `findBy...` waits automatically for async DOM updates.

<br>

### Mocking APIs (fetch/axios)

```js
jest.mock("axios");
import axios from "axios";
```

```js
axios.get.mockResolvedValue({ data: { name: "John" } });
```

Then assert DOM rendering from API result.

<br>

### Testing Form Inputs

```jsx
<input placeholder="Email" />
```

```js
const input = screen.getByPlaceholderText("Email");
await userEvent.type(input, "john@gmail.com");
expect(input).toHaveValue("john@gmail.com");
```

<br>

### Bonus Real-world Expectations

**1. Basic Jest Test Example**
```js
// sum.js
function sum(a, b) {
  return a + b;
}
module.exports = sum;
```

```js
// sum.test.js
const sum = require('./sum');

describe("Sum function", () => {
  test("adds two numbers", () => {
    expect(sum(2, 3)).toBe(5);
  });
});
```

<br>

**2. Async Test Example**

```js
// user.js
async function fetchUser() {
  return { id: 1, name: "John" };
}
module.exports = fetchUser;
```

```js
// user.test.js
const fetchUser = require('./user');

test("resolves user", async () => {
  const user = await fetchUser();
  expect(user).toEqual({ id: 1, name: "John" });
});
```

<br>

**3. Mocking Example (`jest.fn`)**

```js
function greet(getName) {
  return `Hello ${getName()}`;
}

test("mock injected function", () => {
  const mockFn = jest.fn().mockReturnValue("Pradeep");
  expect(greet(mockFn)).toBe("Hello Pradeep");
  expect(mockFn).toHaveBeenCalledTimes(1);
});
```

<br>

**4. Mocking External Modules (Axios)**

```js
// api.js
const axios = require("axios");

async function getUsers() {
  const res = await axios.get("/users");
  return res.data;
}
module.exports = getUsers;
```

```js
// api.test.js
jest.mock("axios");
const axios = require("axios");
const getUsers = require("./api");

test("fetch users", async () => {
  axios.get.mockResolvedValue({ data: [{ id: 1 }] });

  const users = await getUsers();
  expect(users).toEqual([{ id: 1 }]);
  expect(axios.get).toHaveBeenCalledWith("/users");
});
```

<br>

**5. Example Snapshot Test**

```js
test("object snapshot", () => {
  const user = { id: 1, name: "John" };
  expect(user).toMatchSnapshot();
});
```

<br>

### Below is the real code and its example

in axios instance ie src/api/axiosInstance.js

<details>

```js
import axios from "axios";

// One shared Axios instance for the whole application.
const axiosInstance = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json"
  }
});

// Request interceptor: runs before every request.
// Add auth tokens here when your application has authentication.
axiosInstance.interceptors.request.use(
  (config) => {
    // Example:
    // const token = localStorage.getItem("accessToken");
    // if (token) config.headers.Authorization = `Bearer ${token}`;

    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor: central place for common response handling.
axiosInstance.interceptors.response.use(
  (response) => response,
  (error) => {
    // Handle common errors here if needed (401, 403, 500, etc.).
    return Promise.reject(error);
  }
);

export default axiosInstance;
```

<br>

In src\api\userService.js

<details>

```js
import axiosInstance from "./axiosInstance";

// API service layer: components do not need to know endpoint details.
export async function getUsers(signal) {
  const response = await axiosInstance.get("/users", { signal });
  return response.data;
}
```

<br>

src\App.jsx

</details>

```js
import { useEffect, useState } from "react";
import { getUsers } from "./api/userService";
import UserTable from "./components/UserTable";

export default function App() {
  const [users, setUsers] = useState([]);
  const [status, setStatus] = useState("loading");
  const [error, setError] = useState("");

  // Parent component consumes the API service.
  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setStatus("loading");
        setError("");

        const data = await getUsers(controller.signal);
        setUsers(data);
        setStatus("success");
      } catch (err) {
        if (err.name !== "AbortError" && err.code !== "ERR_CANCELED") {
          setError(
            err.response?.data?.message ||
            err.message ||
            "Something went wrong"
          );
          setStatus("error");
        }
      }
    }

    loadUsers();

    return () => controller.abort();
  }, []);

  function handleRemoveUser(userId) {
    setUsers((currentUsers) =>
      currentUsers.filter((user) => user.id !== userId)
    );
  }

  if (status === "loading") {
    return <p role="status">Loading users...</p>;
  }

  if (status === "error") {
    return <p role="alert">Error: {error}</p>;
  }

  return (
    <main className="page">
      <h1>Users</h1>
      <p className="hint">
        Search by name, email, or company. Click Remove to delete a row.
      </p>

      <UserTable users={users} onRemoveUser={handleRemoveUser} />
    </main>
  );
}
```
</details>

<br>

src\components\UserTable.jsx

<details>

```js
import { useMemo, useState } from "react";

export default function UserTable({ users, onRemoveUser }) {
  const [searchText, setSearchText] = useState("");

  const filteredUsers = useMemo(() => {
    const query = searchText.trim().toLowerCase();

    if (!query) return users;

    return users.filter((user) => {
      const searchableText = [
        user.name,
        user.email,
        user.company?.name
      ].join(" ").toLowerCase();

      return searchableText.includes(query);
    });
  }, [users, searchText]);

  return (
    <section>
      <label htmlFor="user-search">Filter users</label>
      <input
        id="user-search"
        type="search"
        placeholder="Search name, email, or company..."
        value={searchText}
        onChange={(event) => setSearchText(event.target.value)}
      />

      <p aria-live="polite" className="result-count">
        Showing {filteredUsers.length} of {users.length} users
      </p>

      <div className="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>Name</th>
              <th>Email</th>
              <th>Company</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody>
            {filteredUsers.length > 0 ? (
              filteredUsers.map((user) => (
                <tr key={user.id}>
                  <td>{user.name}</td>
                  <td>{user.email}</td>
                  <td>{user.company?.name ?? "—"}</td>
                  <td>
                    <button
                      type="button"
                      onClick={() => onRemoveUser(user.id)}
                      aria-label={`Remove ${user.name}`}
                    >
                      Remove
                    </button>
                  </td>
                </tr>
              ))
            ) : (
              <tr>
                <td colSpan="4" className="empty-state">
                  No users found.
                </td>
              </tr>
            )}
          </tbody>
        </table>
      </div>
    </section>
  );
}
```

</details>


<br>

### Here the testing code

src\__tests__\App.test.jsx

<details>

```js
jest.mock("../api/userService", () => ({
  getUsers: jest.fn()
}));

import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import App from "../App";
import { getUsers } from "../api/userService";

const mockUsers = [
  {
    id: 1,
    name: "Leanne Graham",
    email: "leanne@example.com",
    company: { name: "Romaguera-Crona" }
  },
  {
    id: 2,
    name: "Ervin Howell",
    email: "ervin@example.com",
    company: { name: "Deckow-Crist" }
  },
  {
    id: 3,
    name: "Clementine Bauch",
    email: "clementine@example.com",
    company: { name: "Romaguera-Crona" }
  }
];

describe("Users page", () => {
  beforeEach(() => {
    jest.clearAllMocks();
    getUsers.mockResolvedValue(mockUsers);
  });

  it("calls the API service and renders returned users", async () => {
    render(<App />);

    expect(screen.getByRole("status")).toHaveTextContent("Loading users");
    expect(await screen.findByText("Leanne Graham")).toBeInTheDocument();
    expect(screen.getByText("Ervin Howell")).toBeInTheDocument();
    expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();
    expect(getUsers).toHaveBeenCalledTimes(1);
  });

  it("filters users as the user types", async () => {
    const user = userEvent.setup();
    render(<App />);

    await screen.findByText("Leanne Graham");
    await user.type(
      screen.getByRole("searchbox", { name: "Filter users" }),
      "clementine"
    );

    expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();
    expect(screen.queryByText("Leanne Graham")).not.toBeInTheDocument();
    expect(screen.queryByText("Ervin Howell")).not.toBeInTheDocument();
    expect(screen.getByText("Showing 1 of 3 users")).toBeInTheDocument();
  });

  it("removes the selected row", async () => {
    const user = userEvent.setup();
    render(<App />);

    await screen.findByText("Leanne Graham");
    await user.click(
      screen.getByRole("button", { name: "Remove Ervin Howell" })
    );

    expect(screen.queryByText("Ervin Howell")).not.toBeInTheDocument();
    expect(screen.getByText("Leanne Graham")).toBeInTheDocument();
    expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();
    expect(screen.getByText("Showing 2 of 2 users")).toBeInTheDocument();
  });

  it("shows an empty state when no users match", async () => {
    const user = userEvent.setup();
    render(<App />);

    await screen.findByText("Leanne Graham");
    await user.type(
      screen.getByRole("searchbox", { name: "Filter users" }),
      "not-a-real-user"
    );

    expect(screen.getByText("No users found.")).toBeInTheDocument();
  });

  it("shows an error when the API service rejects", async () => {
    getUsers.mockRejectedValueOnce(new Error("Network unavailable"));
    render(<App />);

    expect(await screen.findByRole("alert")).toHaveTextContent(
      "Network unavailable"
    );
  });
});
```

</details>


### Testing code understanding


This is a **Jest + React Testing Library test file** that tests a Users page in a React application.

It verifies five important things:

1. API is called and users are displayed.
2. Search/filter functionality works.
3. A selected user can be removed.
4. Empty state is displayed when no users match.
5. An error message is displayed when the API fails.


### 1. Mocking the API service or we have mocked the function here

```js
jest.mock("../api/userService", () => ({
  getUsers: jest.fn()
}));
```

It doesn't execute the actual API logic. Instead, it creates a fake function whose behavior we can control.

For example:

```js
getUsers.mockResolvedValue(mockUsers);
```

This tells the mocked function:

Whenever someone calls `getUsers()`, return a Promise that resolves with `mockUsers`.

<br>

### Importing dependencies

Some important methods:

| Method          | Purpose                                     |
| --------------- | ------------------------------------------- |
| `getByText()`   | Finds an element by visible text            |
| `getByRole()`   | Finds an element by accessibility role, used when we have added role="something" in the html      |
| `queryByText()` | Finds an element or returns null, use it when we are testing the content should not be in the DOM            |
| `findByText()`  | Asynchronously waits for an element, test the content after the api call         |
| `findByRole()`  | Asynchronously waits for an element by role |

<br>

### getUsers import

```js
import { getUsers } from "../api/userService";
```

We import the mocked `getUsers` function so we can configure its response and verify how `many times it was called`.

```js
expect(getUsers).toHaveBeenCalledTimes(1);
```


<br>

### beforeEach() – Resetting test setup

```js
beforeEach(() => {
  jest.clearAllMocks();
  getUsers.mockResolvedValue(mockUsers);
});
```

This is very important.

`beforeEach()` executes before every individual test case inside this `describe` block.

We have two statements here.

<br>

### getUsers.mockResolvedValue(mockUsers)

```js
getUsers.mockResolvedValue(mockUsers);
```

This configures our mocked API to return a resolved Promise containing the mock users.

Internally, it is conceptually similar to:

```js
getUsers.mockImplementation(() => {
  return Promise.resolve(mockUsers);
});
```

<br>

### First test – API call and rendering users

```js
it("calls the API service and renders returned users", async () => {
  render(<App />);

  expect(screen.getByRole("status")).toHaveTextContent("Loading users");

  expect(await screen.findByText("Leanne Graham")).toBeInTheDocument();

  expect(screen.getByText("Ervin Howell")).toBeInTheDocument();

  expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();

  expect(getUsers).toHaveBeenCalledTimes(1);
});
```

<br>

**Wait for the API response**

```js
expect(await screen.findByText("Leanne Graham"))
  .toBeInTheDocument();
```

This is one of the most important concepts in React Testing Library.

Why `findByText()` instead of `getByText()`?

Because API calls are asynchronous.

When the component first renders, the users might not be available yet.

`findByText()` waits for the element to appear.

Once the element appears, the Promise resolves.

`toBeInTheDocument()` verifies that the element exists in the DOM.

<br>

**Verify other users**

```js
expect(screen.getByText("Ervin Howell")).toBeInTheDocument();

expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();
```

We already waited for the first user.

That means the API response has been processed and all three users should be rendered.

So we can use synchronous `getByText()` for the remaining users.

<br>

**Verify API call count**

```js
expect(getUsers).toHaveBeenCalledTimes(1);
```

This verifies that our API service was called exactly once.

<br>

### Second test – Filtering users

```js
it("filters users as the user types", async () => {
  const user = userEvent.setup();
  render(<App />);

  await screen.findByText("Leanne Graham");

  await user.type(
    screen.getByRole("searchbox", { name: "Filter users" }),
    "clementine"
  );

  expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();

  expect(screen.queryByText("Leanne Graham")).not.toBeInTheDocument();

  expect(screen.queryByText("Ervin Howell")).not.toBeInTheDocument();

  expect(screen.getByText("Showing 1 of 3 users")).toBeInTheDocument();
});
```

This test verifies that search functionality works correctly.

<br>

**Step 1: Create a user interaction instance**

```js
const user = userEvent.setup();
```

This creates an instance that we use to simulate user interactions.

For example:

```js
await user.click(button);
await user.type(input, "hello");
```

<br>

**Find the search input and type**

```js
await user.type(
  screen.getByRole("searchbox", { name: "Filter users" }),
  "clementine"
);
```

Let's understand this.

`getByRole("searchbox")`

Finds an input whose accessible role is `searchbox`.

For example:

```js
<input
  type="search"
  aria-label="Filter users"
/>
```

<br>

**Verify non-matching users**

```js
expect(screen.queryByText("Leanne Graham")).not.toBeInTheDocument();

expect(screen.queryByText("Ervin Howell")).not.toBeInTheDocument();
```

Here we are using `queryByText()`.

Why?

Because we expect these elements NOT to exist in the DOM.

Let's understand the difference:

| Query           | If element doesn't exist     |
| --------------- | ---------------------------- |
| `getByText()`   | Throws an error              |
| `queryByText()` | Returns `null`               |
| `findByText()`  | Waits and eventually rejects |

That's why `queryByText()` is suitable for negative assertions.

<br>

### Third test – Removing a user

```js
it("removes the selected row", async () => {
  const user = userEvent.setup();
  render(<App />);

  await screen.findByText("Leanne Graham");

  await user.click(
    screen.getByRole("button", { name: "Remove Ervin Howell" })
  );

  expect(screen.queryByText("Ervin Howell")).not.toBeInTheDocument();

  expect(screen.getByText("Leanne Graham")).toBeInTheDocument();

  expect(screen.getByText("Clementine Bauch")).toBeInTheDocument();

  expect(screen.getByText("Showing 2 of 2 users")).toBeInTheDocument();
});
```

<br>

**Create user instance and render**

```js
const user = userEvent.setup();
render(<App />);
```

<br>

**Wait for data**

```js
await screen.findByText("Leanne Graham");
```

Wait until users are rendered.

<br>

**Find and click the remove button**

```js
await user.click(
  screen.getByRole("button", { name: "Remove Ervin Howell" })
);
```


**Important difference:**

| Method                    | Behavior                    |
| ------------------------- | --------------------------- |
| `mockResolvedValue()`     | Returns a resolved Promise  |
| `mockRejectedValue()`     | Returns a rejected Promise  |
| `mockResolvedValueOnce()` | Resolves only the next call |
| `mockRejectedValueOnce()` | Rejects only the next call  |

The `Once` methods are particularly useful when we want to override behavior for just one API call.

<br>

### Important Jest and React Testing Library methods – Quick revision

These are particularly important for frontend interviews.

| Method                    | Meaning                                |
| ------------------------- | -------------------------------------- |
| `jest.mock()`             | Replaces an actual module with a mock  |
| `jest.fn()`               | Creates a mock function                |
| `jest.clearAllMocks()`    | Clears mock call history               |
| `mockResolvedValue()`     | Makes a mock return a resolved Promise |
| `mockRejectedValue()`     | Makes a mock return a rejected Promise |
| `mockRejectedValueOnce()` | Rejects only the next call             |
| `describe()`              | Groups related tests                   |
| `it()` / `test()`         | Defines an individual test             |
| `beforeEach()`            | Runs before every test                 |
| `render()`                | Renders a React component              |
| `screen`                  | Provides DOM query methods             |
| `userEvent.setup()`       | Creates a user interaction instance    |
| `user.type()`             | Simulates typing                       |
| `user.click()`            | Simulates clicking                     |
| `expect()`                | Starts an assertion                    |
| `toBeInTheDocument()`     | Checks whether an element exists       |
| `toHaveBeenCalledTimes()` | Checks mock call count                 |

<br>

### Test for when we click on something and api is called

```js
it("calls API with correct payload when button is clicked", async () => {
  const user = userEvent.setup();

  getUsers.mockResolvedValue(mockUsers);

  render(<App />);

  const payload = {
    name: "Pradeep",
    email: "pradeep@example.com",
    company: "OpenAI"
  };

  await user.click(
    screen.getByRole("button", { name: "Fetch Users" })
  );

  expect(getUsers).toHaveBeenCalledWith(payload);

  expect(getUsers).toHaveBeenCalledTimes(1);

  expect(await screen.findByText("Leanne Graham"))
    .toBeInTheDocument();
});
```


> ### Testing with the store

Code of normal component

<details>

counterSlice.js
```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: {
    value: 0,
  },
  reducers: {
    increment: (state) => {
      state.value += 1;
    },
    decrement: (state) => {
      state.value -= 1;
    },
  },
});

export const { increment, decrement } = counterSlice.actions;

export default counterSlice.reducer;
```

store.js
```js
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

Counter.jsx
```js
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { increment, decrement } from "./counterSlice";

const Counter = () => {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h2 data-testid="count">{count}</h2>

      <button onClick={() => dispatch(increment())}>
        Increment
      </button>

      <button onClick={() => dispatch(decrement())}>
        Decrement
      </button>
    </div>
  );
};

export default Counter;
```

</details>

Below is the testing code

```js
import { render, screen, fireEvent } from "@testing-library/react";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "./counterSlice";
import Counter from "./Counter";

const renderWithRedux = (initialState = { counter: { value: 0 } }) => {
  const store = configureStore({
    reducer: {
      counter: counterReducer,
    },
    preloadedState: initialState,
  });

  render(
    <Provider store={store}>
      <Counter />
    </Provider>
  );

  return store;
};

describe("Counter Component", () => {
  test("should get the initial value from Redux store", () => {
    renderWithRedux({ counter: { value: 10 } });

    expect(screen.getByTestId("count")).toHaveTextContent("10");
  });

  test("should increment the Redux store value", () => {
    const store = renderWithRedux();

    fireEvent.click(screen.getByText("Increment"));

    expect(store.getState().counter.value).toBe(1);
    expect(screen.getByTestId("count")).toHaveTextContent("1");
  });

  test("should decrement the Redux store value", () => {
    const store = renderWithRedux();

    fireEvent.click(screen.getByText("Decrement"));

    expect(store.getState().counter.value).toBe(-1);
    expect(screen.getByTestId("count")).toHaveTextContent("-1");
  });

  test("should update UI when Redux store changes", () => {
    const store = renderWithRedux();

    store.dispatch({ type: "counter/increment" });

    expect(screen.getByTestId("count")).toHaveTextContent("1");
  });
});
```