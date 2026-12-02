#  MERN Stack Training Diary – Day 25
**Date:** 24 July 2026

#  Topic: React Context API (AuthContext) for User Authentication

Today was the twenty-fifth day of my MERN Stack training. The main focus of today's session was learning the **React Context API** in detail. I understood why Context is required in React applications and how it helps in managing global data without passing props through multiple components.
To understand the concept practically, I created an **AuthContext** for user authentication. Using this context, I stored the logged-in user's information, retrieved it from **Local Storage**, and made it accessible throughout the application. Finally, I integrated the AuthContext into the application by wrapping the root component with **AuthProvider** and used it inside the **Header** component to display either the logged-in user's name or the Sign In and Sign Up links.

---

#  Introduction to React Context API

The session began with learning about the **React Context API**.

I learned that Context API is a built-in feature of React used to share data globally between components without passing props manually through every intermediate component (a process known as **prop drilling**).

Using Context makes React applications cleaner, easier to manage, and more scalable.

### Advantages of Context API

- Avoids prop drilling.
- Shares data globally across components.
- Makes code cleaner and easier to maintain.
- Useful for authentication, themes, language settings, and user information.
- Improves code reusability.

---

#  Creating AuthContext

After understanding the theory, I created a new folder named **context** inside the **src** folder and created a file named **AuthContext.jsx**.

This file is responsible for storing and managing the logged-in user's information globally.

### AuthContext.jsx

```jsx
import { createContext, useContext, useState, useEffect } from "react";

// 1. Create Context
export const AuthContext = createContext();

// 2. Create Provider
export const AuthProvider = ({ children }) => {

  const [user, setUser] = useState("");

  useEffect(() => {
    const get_user = localStorage.getItem("user");
    setUser(JSON.parse(get_user));
  }, []);

  const storeUser = (userData) => {
    setUser(userData);
    localStorage.setItem("user", JSON.stringify(userData));
  };

  return (
    <AuthContext.Provider
      value={{ user, storeUser }}
    >
      {children}
    </AuthContext.Provider>
  );
};

// 3. Create Custom Hook
export const useAuth = () => {
  const context = useContext(AuthContext);
  return context;
};
```

---

#  Understanding AuthContext Step by Step

## 1️ Creating Context

```jsx
export const AuthContext = createContext();
```

### Explanation

- Creates a global context.
- Allows data to be shared throughout the application.

---

## 2️ Creating AuthProvider

```jsx
export const AuthProvider = ({ children }) => {
```

### Explanation

The **Provider** wraps the entire application and makes the authentication data available to all child components.

---

## 3️ Managing User State

```jsx
const [user, setUser] = useState("");
```

### Explanation

The `useState` hook stores the currently logged-in user's information.

---

## 4️ Loading User from Local Storage

```jsx
useEffect(() => {
    const get_user = localStorage.getItem("user");
    setUser(JSON.parse(get_user));
}, []);
```

### Explanation

Whenever the application loads:

- Reads the user data from Local Storage.
- Converts it back into an object using `JSON.parse()`.
- Updates the React state.

This keeps the user logged in even after refreshing the page.

---

## 5️ Storing User Information

```jsx
const storeUser = (userData) => {

    setUser(userData);

    localStorage.setItem(
        "user",
        JSON.stringify(userData)
    );

};
```

### Explanation

This function performs two tasks:

- Updates the React state.
- Stores user data permanently inside Local Storage.

---

## 6️ Providing Context

```jsx
<AuthContext.Provider
    value={{ user, storeUser }}
>
    {children}
</AuthContext.Provider>
```

### Explanation

This makes the `user` and `storeUser()` function available to every component inside the application.

---

## 7️ Creating Custom Hook

```jsx
export const useAuth = () => {

    const context = useContext(AuthContext);

    return context;

};
```

### Explanation

Instead of writing:

```jsx
useContext(AuthContext)
```

inside every component, I created a reusable custom hook named:

```jsx
useAuth()
```

which makes the code cleaner and easier to use.

---

#  Using AuthProvider in main.jsx

After creating the context, I connected it with my entire React application by wrapping the App component with **AuthProvider**.

### main.jsx

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";
import { AuthProvider } from "./context/AuthContext.jsx";

createRoot(document.getElementById("root")).render(

  <StrictMode>

    <AuthProvider>

      <App />

    </AuthProvider>

  </StrictMode>

);
```

### Explanation

Wrapping the application with `AuthProvider` makes authentication data available to every component inside the application.

---

#  Using Context in Header Component

After connecting the provider, I used the context inside **Header.jsx**.

### Header.jsx

```jsx
import React from "react";
import { Link } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

const Header = () => {

  const { user } = useAuth();

  return (

    <header>

      <div className="logo">Logo</div>

      <nav>

        <div>
          <Link className="link" to="/">
            Home
          </Link>
        </div>

        <div>
          <Link className="link" to="/product">
            Product
          </Link>
        </div>

        <div>
          <Link className="link" to="/about">
            About
          </Link>
        </div>

        <div>
          <Link className="link" to="/contact">
            Contact
          </Link>
        </div>

      </nav>

      {user ? (

        <span>
          Welcome, {user.name}
        </span>

      ) : (

        <div className="auth">

          <div>
            <Link className="link" to="/signin">
              Sign In
            </Link>
          </div>

          <div>
            <Link className="link" to="/signup">
              Sign Up
            </Link>
          </div>

        </div>

      )}

    </header>

  );

};

export default Header;
```

---

#  Conditional Rendering Using Context

Inside the Header component, I used **Conditional Rendering**.

```jsx
{user ? (
    <span>Welcome, {user.name}</span>
) : (
    Login and Signup Links
)}
```

### Explanation

If a user is logged in:

```
Welcome, Chanchal
```

is displayed.

Otherwise:

- Sign In
- Sign Up

links are displayed.

This creates a dynamic navigation bar based on the user's login status.

---

#  Flow of Authentication Context

```
User Login

        ↓

storeUser(userData)

        ↓

React State Updated

        ↓

User Saved in Local Storage

        ↓

AuthProvider

        ↓

Context Shared Globally

        ↓

Header Component

        ↓

Display Welcome User
or
Sign In / Sign Up
```

---

#  Key Learning Outcomes

- Learned the importance of React Context API.
- Understood the problem of prop drilling.
- Created an `AuthContext` for authentication.
- Learned how to create Context using `createContext()`.
- Created an `AuthProvider` component.
- Managed authentication state using `useState`.
- Used `useEffect` to load user data from Local Storage.
- Learned how to store user data using `localStorage`.
- Created a reusable custom hook using `useContext`.
- Wrapped the React application with `AuthProvider`.
- Used Context inside the Header component.
- Implemented conditional rendering based on user login status.
- Improved understanding of global state management in React.

---


---

**Status:**  Day 25 Successfully Completed
