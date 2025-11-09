## 🔹1.React Fundamentals & Basics

#### 1. What is React.js? Why is it used?

**React.js** is a JavaScript library for building fast and interactive UIs using reusable components. Developed by Facebook.

 <!-- Key Characteristics  -->

- **Component-Based Architecture**: UIs are built using reusable components
- **Virtual DOM**: Efficiently updates only changed parts of the real DOM
- **Declarative Syntax**: Describes "what" should be rendered rather than "how"

<!-- Why React is Used -->

1. **Performance**: Virtual DOM minimizes expensive DOM operations
2. **Reusability**: Components can be reused across the application
3. **One Way Data Flow**: Makes state management more predictable
4. **Rich Ecosystem**: Large community support and extensive third-party libraries

#### 2.What is the Virtual DOM? How does it work in React?

The Virtual DOM (VDOM) is a lightweight copy of the actual DOM that React uses to improve performance by minimizing direct DOM updates.

**How Does It Work in React**

- Render – React creates a Virtual DOM representation of the UI.

- Diffing – When state or props change, React compares the new Virtual DOM with the previous one (Reconciliation).

- Updating – React identifies changes and updates only the necessary parts of the real DOM

#### 3.What are Components in React? Types of components? (Functional & Class-based)

Components are the reusable building blocks of a React application. They encapsulate UI logic and structure, making code modular and maintainable.

```javascript
// Funcitonal
// Defined as JavaScript functions
// Originally stateless, but with React Hooks, they can manage state and side effects.

const Greeting = ({ name }) => <h1>Hello, {name}!</h1>;

// Class
// Defined as ES6 classes extending React.Component.
// Have built-in state  and lifecycle methods

class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

#### 4.What is JSX? Why do we use it?

JSX (JavaScript XML) is a syntax extension for JavaScript used in React to write HTML-like code inside JavaScript.

Why do we use JSX?

- Easier to Write UI Logic
- Improves Readability
- Optimized Performance

#### 5. What are Props in React? How to pass data between components?

Props (short for "properties") are read-only objects used to pass data from a parent component to a child component in React.

```jsx
//Data is passed as attributes in JSX and accessed inside the child component using props.
const Parent = () => {
  return <Child name="John" age={25} />;
};
```

#### 6.What is State in React? How is it different from Props?

State is a built-in React object used to store and manage dynamic data within a component. It allows components to re-render when data changes.

- State is mutable and managed within a component, triggering re-renders on updates. Props are immutable, passed from parent to child, and do not change within the receiving component.

- State is used for dynamic UI behavior, while props handle data transfer between components.

```jsx
//

import { useState } from 'react';

const Counter = () => {
  const [count, setCount] = useState(0); // State declaration

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
};
```

#### 7.What is the difference between controlled and uncontrolled components?

In controlled components, React manages input values using state, ensuring better control and validation. In uncontrolled components, the DOM handles input values,accessed via useRef.

```jsx
const [name, setName] = useState('');

return (
  <input type="text" value={name} onChange={(e) => setName(e.target.value)} />
);
const inputRef = useRef();

return <input type="text" ref={inputRef} />;
```

#### 8. What is conditional rendering in React? How to implement it?

Conditional rendering in React means showing or hiding elements in the UI based on certain conditions —

```jsx
//Using if/esle
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h2>Welcome back!</h2>;
  } else {
    return <h2>Please log in</h2>;
  }
}
//using  ternary
<h2>{isLoggedIn ? 'Welcome back!' : 'Please log in'}</h2>;
//usign logical && (short-circuit)
```

## 🔹2.React Hooks (Core)

#### 9.What are Hooks in React? Why were they introduced?

Hooks are special functions in React that allow you to use state and other React features in functional components . They were introduced in React 16.8 to simplify code, make it more reusable, and avoid the complexities of class components.

#### 10.What is useState()? How does it work?

useState() is a React hook that allows you to add state management to functional components.

- When you call useState(), it returns an array with two elements
- The first element of the array is the current state value, and the second is the function that allows you to update that state.
- When the state is updated using the state updater function, React re-renders the component with the new state value.

```jsx
import React, { useState } from 'react';

function Counter() {
  // Declare state variable 'count' and its updater function 'setCount'
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

#### 11.What is useEffect()? Explain with example.

useEffect() is a React hook that lets you perform side effects in functional components. Side effects are operations that interact with the outside world, such as fetching data, updating the DOM, or subscribing to events.
useEffect() runs after the component renders, and it allows you to specify when the effect should run, such as:

- After every render.
- Only when certain values (dependencies) change.
- Once when the component mounts (componentDidMount).

```jsx
import React, { useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log(`Count updated: ${count}`);
  }, [count]); // runs only when 'count' changes

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Click</button>
    </div>
  );
}

export default Counter;
```

#### 12.What is useContext()? How to use React Context API?

useContext() is a React Hook that allows functional components to access the React Context API. It provides a way to share data between components without passing props manually at every level.
How to use React Context Api:

- Create a Context using React.createContext().
- Provide the context using the Context.Provider.
- Consume the context in any child component using useContext().

```jsx
import React, { createContext, useContext, useState } from 'react';

// 1. Create Context
const ThemeContext = createContext();

// 2. Provide Context
function App() {
  const [theme, setTheme] = useState('dark');

  return (
    <ThemeContext.Provider value={theme}>
      <ChildComponent />
    </ThemeContext.Provider>
  );
}

// 3. Consume Context using useContext
function ChildComponent() {
  const theme = useContext(ThemeContext); // Access context value
  return <p>The current theme is: {theme}</p>;
}
```

## 🔹3.Component Communication & State Management

#### 13.What is prop drilling and how can it be avoided?

Prop drilling is when you pass data from a parent component to deeply nested child component . even if one of those children don’t need that data.

```jsx
function App() {
  const username = 'Arafat';
  return <Parent username={username} />;
}

function Parent({ username }) {
  return <Child username={username} />;
}

function Child({ username }) {
  return <GrandChild username={username} />;
}

function GrandChild({ username }) {
  return <p>Hello, {username}</p>;
}
//avoid propdilling
import React, { createContext, useContext } from 'react';

const UserContext = createContext();

function App() {
  return (
    <UserContext.Provider value="Arafat">
      <GrandChild />
    </UserContext.Provider>
  );
}

function GrandChild() {
  const username = useContext(UserContext);
  return <p>Hello, {username}</p>;
}
```

#### 14.What is lifting state up in React?

Lifting state up means moving state to the closest common parent component so that multiple child components can share and access the same state.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <CounterSetter count={count} setCount={setCount} />
      <CounterDisplay count={count} />
    </>
  );
}

function CounterSetter({ count, setCount }) {
  return <button onClick={() => setCount(count + 1)}>Increment</button>;
}

function CounterDisplay({ count }) {
  return <h3>Count is: {count}</h3>;
}
```

#### 15.What are higher-order components (HOCs)?

A Higher-Order Component (HOC) is a function that takes a component as input and returns a new component with extra features.

```jsx
// Original component
function Welcome(props) {
  return <h2>Welcome, {props.name}!</h2>;
}

// HOC function
function withTitle(WrappedComponent) {
  return function NewComponent(props) {
    return (
      <div>
        <h1>This is a title</h1>
        <WrappedComponent {...props} />
      </div>
    );
  };
}

// Create enhanced component
const WelcomeWithTitle = withTitle(Welcome);
<WelcomeWithTitle name="Awal" />;
```

## 🔹4.React Advanced Hooks and Concepts

#### 16.What is useReducer()? When should we use it?

useReducer() is a React Hook used for managing complex state logic in functional components. It takes a reducer function and an initial state, and returns the current state along with a dispatch function to update that state.
We use useReducer() when:

- State logic is complex
- depends on previous state.
- You have multiple related state values.
- You want a more organized structure .

```jsx
import React, { useReducer } from 'react';
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <>
      <p>Count: {state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
    </>
  );
}
```

#### 17.What is useRef()? How to use it?

useRef() is a React Hook that lets you create a mutable reference that persists across re-renders.
It's used to access DOM elements or store values without causing re-renders.

```jsx
//1
import React, { useRef, useEffect } from 'react';

function LoginForm() {
  const inputRef = useRef(null); // DOM ধরার জন্য

  useEffect(() => {
    inputRef.current.focus(); // কম্পোনেন্ট লোড হওয়ার সাথে সাথে ফোকাস
  }, []);

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Username" />
    </div>
  );
}

//2
import React, { useState, useRef, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = useRef(); // আগের মান রাখার জন্য

  useEffect(() => {
    prevCount.current = count; // প্রতিবার count আপডেট হলে আগের মান রাখো
  }, [count]);

  return (
    <div>
      <h3>Current: {count}</h3>
      <h4>Previous: {prevCount.current}</h4>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

#### 18. What are React Fragments? Why use them?

React Fragments let you group multiple elements without adding extra nodes to the DOM.

```jsx
<>
  <h1>Hello</h1>
  <p>This is a paragraph</p>
</>
```

#### 19. What are React Portals? When to use them?

React Portals provide a way to render a child component into a different part of the DOM — outside the main React component tree.
when to use them:

- Render components outside the root hierarchy
- Avoid CSS issues like overflow, z-index, or stacking context

```jsx
import ReactDOM from 'react-dom';

function Modal({ children }) {
  return ReactDOM.createPortal(
    <div className="modal">{children}</div>,
    document.getElementById('modal-root') // Outside #root
  );
}

//html
<div id="root"></div>
<div id="modal-root"></div>

```

#### 20.What are keys in React and why are they important?

In React, keys are special attributes that help React identify which items have changed, been added, or removed when rendering lists.
Why are Keys Important?

- Improve performance by helping React efficiently update the DOM
- Prevent unexpected bugs during re-renders
- Without keys, React may reorder or reuse

```jsx
const users = [
  { id: 1, name: 'Ali' },
  { id: 2, name: 'Nila' },
];

return (
  <ul>
    {users.map((user) => (
      <li key={user.id}>{user.name}</li> // 🔑 key used here
    ))}
  </ul>
);
```

## 🔹5.Handling API & Forms

#### 21.How to make API calls in React? (Using fetch/axios)

React doesn't come with built-in support for HTTP requests, but you can use:

- fetch (built-in in browsers)
- axios (popular external library)

```jsx
//usign Fetch
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((res) => res.json())
      .then((data) => setUsers(data))
      .catch((err) => console.error(err));
  }, []);

  return (
    <div>
      <h2>Users</h2>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
//using Axios
//npm install axios
import axios from 'axios';
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    axios
      .get('https://jsonplaceholder.typicode.com/users')
      .then((response) => setUsers(response.data))
      .catch((error) => console.error(error));
  }, []);

  return (
    <div>
      <h2>Users</h2>
      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </div>
  );
}
```

#### 22. How to handle forms in React? What is controlled form?

In React, forms are usually handled by making the input fields controlled components. This means their values are controlled by React state instead of the DOM.

```jsx
import { useState } from 'react';

function MyForm() {
  const [name, setName] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Submitted: ${name}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter your name"
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## 🔹6.Performance Optimization

#### 22.What is useCallback() How and when to use them?

useCallback() is used to memoize a function, so it doesn’t get recreated unless its dependencies change.
Useful to prevent unnecessary re-renders when passing functions to child components.

```jsx
import React, { useCallback } from 'react';

export default function CallbackExample() {
  const handleClick = useCallback(() => {
    console.log('Button clicked');
    alert('Button clicked!');
  }, []); // Dependency array: only created once

  return (
    <div className="text-center mt-5">
      <h2 className="mb-4">useCallback Example</h2>
      <button
        onClick={handleClick}
        className="bg-blue-500 text-white px-4 py-2 rounded"
      >
        Click Me
      </button>
    </div>
  );
}
```

#### 23. What is useMemo()? How and when to use?

useMemo() is used to memoize a value that is the result of a complex calculation, and only recalculates when dependencies change.

```jsx
const expensiveValue = useMemo(() => {
  return heavyCalculation(num);
}, [num]);
```

#### 24. What is React.memo()? How does it help in performance?

React.memo() is a higher-order component that helps optimize performance by preventing unnecessary re-renders of functional components.
🔍 How it Works:

- React.memo() remembers the last props passed to a component.
- If the props don't change, it skips re-rendering that component.

```jsx
const Greeting = React.memo(function Greeting({ name }) {
  console.log('Rendering Greeting...');
  return <h2>Hello, {name}</h2>;
});

//
function App() {
  const [count, setCount] = useState(0);

  return (
    <>
      <Greeting name="Awal" />
      <button onClick={() => setCount(count + 1)}>Click {count}</button>
    </>
  );
}
```

#### 25.What is lazy loading in React? How to implement code splitting?

Lazy loading in React means loading components only when they’re needed, not all at once when the app starts.

🧠 Why Use Lazy Loading?

- Reduces initial bundle size
- Improves page load time
- Loads heavy components only when required

```jsx
import React, { Suspense } from 'react';

// Lazy-loaded component
const About = React.lazy(() => import('./About'));

function App() {
  return (
    <div>
      <h1>My App</h1>
      {/* Wrap lazy component with Suspense */}
      <Suspense fallback={<p>Loading...</p>}>
        <About />
      </Suspense>
    </div>
  );
}
//React’s React.lazy() + Suspense is one way to implement code splitting.
```

#### 26. What are Error Boundaries in React?

## 🔹7.Routing with React Router

#### 27.What is React Router? Why do we use it?

React Router is a library for handling navigation in React applications.
Why do we use it?

- Lets users navigate between pages like /home, /about, /contact in a React app.
- Keeps the UI in sync with the URL.

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './Home';
import About from './About';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

#### 28.Difference between BrowserRouter, Routes, and Route.

- BrowserRouter:It’s the main wrapper that enables routing in a React app.
- Routes:It’s a container that holds all your <Route /> components.
- Route:It defines a path and the component to show when the path matches.

```jsx
<BrowserRouter>
  ← Sets up router
  <Routes>
    ← Holds all routes
    <Route /> ← Defines each route
  </Routes>
</BrowserRouter>
```

#### 29.What is the use of Link and NavLink in React Router?

🔗 Link: Link is used to navigate between pages without reloading the whole app.It replaces <a> tag in React apps.
🔗 NavLink:NavLink works like Link but it adds styling automatically to show which link is currently active.

```jsx
//Link
import { Link } from 'react-router-dom';

<Link to="/about">Go to About</Link>
//NavLink
<NavLink
  to="/about"
  className={({ isActive }) => (isActive ? 'active' : '')}
>
  About
</NavLink>


```

#### 30. How to handle route parameters and navigate programmatically in React Router?

```jsx
// 🛣️ 1.Handling Route Parameters
// Route parameters let you capture values from the URL (e.g., product ID, user ID).
<Route path="/user/:id" element={<UserProfile />} />;

import { useParams } from 'react-router-dom';

function UserProfile() {
  const { id } = useParams();
  return <h2>User ID: {id}</h2>;
}
//🚀 2. Navigate Programmatically
//
import { useNavigate } from 'react-router-dom';

function Home() {
  const navigate = useNavigate();

  const goToProfile = () => {
    navigate('/profile');
  };

  return <button onClick={goToProfile}>Go to Profile</button>;
}
//
navigate(`/user/${userId}`);
//
navigate(-1); // Go back
navigate(1); // Go forward
```
