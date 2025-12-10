# 📘 Ultimate Guide: Axios Instance Setup & Folder Structure in React

Welcome to the **most complete, beginner‑friendly yet production‑ready guide** for setting up and organizing your Axios instance inside a React project. This README is designed to be your **one and only reference** on this topic — covering **what, why, where, how**, and advanced scaling patterns.

Whether you're a student, a junior dev, or an experienced engineer building scalable frontend architectures, this guide will walk you through everything.

---

# 🌟 Table of Contents

1. [What is Axios?](#what-is-axios)
2. [Why Use an Axios Instance?](#why-use-an-axios-instance)
3. [Where Should the Axios File Live?](#where-should-the-axios-file-live)
4. [Recommended Folder Structures](#recommended-folder-structures)
5. [Complete Production-Ready Axios Instance](#complete-production-ready-axios-instance)
6. [How to Use the Axios Instance](#how-to-use-the-axios-instance)
7. [API Module Architecture (Highly Recommended)](#api-module-architecture-highly-recommended)
8. [Scaling Your API Layer](#scaling-your-api-layer)
9. [Extra Tips & Best Practices](#extra-tips--best-practices)
10. [Common Mistakes to Avoid](#common-mistakes-to-avoid)

---

# 🔵 What is Axios?

Axios is a popular JavaScript library used to make HTTP requests (GET, POST, PUT, DELETE, etc.) from the browser or Node.js.

It’s built on top of XHR (XMLHttpRequest) and offers convenience features like:

* Automatic JSON parsing
* Interceptors
* Better error handling
* Progress tracking
* Timeout support

---

# 🟢 Why Use an **Axios Instance**?

Instead of writing `axios.get(...)` everywhere, a single **pre-configured instance** allows you to:

### ✅ Centralize configuration

* Base URL
* Default headers
* Timeout
* Credentials mode

### ✅ Add logic once for the entire project

* Authentication tokens
* Refresh tokens
* Request/response transformations
* Global error handling

### ✅ Keep your components clean

No repeated boilerplate — just call `api.get('/users')`.

---

# 🟣 Where Should the Axios File Live?

In a React project, Axios is a **service**, not a component, hook, or utility.

The best locations:

* `src/api/axiosClient.js`
* `src/services/axiosClient.js`

These folders represent your **data access layer**, keeping the architecture clean and scalable.

---

# 📂 Recommended Folder Structures

Depending on your project size, pick one of the following.

## 🧩 Basic Structure (Beginners)

```
src/
  api/
    axiosClient.js
  components/
  pages/
```

## 🔧 Standard Production Structure (Most Common)

```
src/
  api/
    axiosClient.js
    auth.js
    users.js
    products.js
  hooks/
  utils/
  components/
  pages/
  context/
```

## 🏢 Enterprise-Grade Scalable Structure

```
src/
  api/
    axiosClient.js
    index.js
    modules/
      auth.js
      users.js
      products.js
      orders.js
      dashboard.js
```

Using `modules/` organizes API endpoints by domain, not by HTTP methods.

---

# 🧨 Complete Production-Ready Axios Instance

Create this file:

📁 `src/api/axiosClient.js`

````markdown
```js
import axios from 'axios';

const axiosClient = axios.create({
  baseURL: 'https://your-api-base-url.com',
  timeout: 10000,
  withCredentials: false,
  headers: {
    'Content-Type': 'application/json'
  }
});

axiosClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('access_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

axiosClient.interceptors.response.use(
  (response) => response.data,
  (error) => {
    if (!error.response) {
      return Promise.reject({ message: 'Network error — server unreachable' });
    }

    const { status } = error.response;

    if (status === 401) {
      console.warn('Unauthorized — possibly expired token');
      // Optionally redirect or refresh token
    }

    return Promise.reject(error.response.data || error.response);
  }
);

export default axiosClient;
```
````

---

# 🟡 How to Use the Axios Instance

## GET Example

```js
import api from '../api/axiosClient';

const users = await api.get('/users');
console.log(users);
```

## POST Example

```js
const result = await api.post('/login', {
  email: 'test@example.com',
  password: '123456'
});
```

## Handling Query Params

```js
api.get('/products', {
  params: { category: 'shoes', page: 2 }
});
```

## Sending FormData

```js
const formData = new FormData();
formData.append('file', file);

api.post('/upload', formData, {
  headers: { 'Content-Type': 'multipart/form-data' }
});
```

---

# 🔥 API Module Architecture (Highly Recommended)

Instead of calling endpoints everywhere, create organized modules.

Example:

📁 `src/api/modules/auth.js`

```js
import api from '../axiosClient';

export const login = (email, password) =>
  api.post('/login', { email, password });

export const register = (data) =>
  api.post('/register', data);
```

📁 `src/api/modules/users.js`

```js
import api from '../axiosClient';

export const getAllUsers = () => api.get('/users');
export const getUserById = (id) => api.get(`/users/${id}`);
export const updateUser = (id, data) => api.put(`/users/${id}`, data);
```

📁 `src/api/index.js`

```js
export * as AuthAPI from './modules/auth';
export * as UsersAPI from './modules/users';
```

Usage:

```js
import { AuthAPI } from '../api';

const user = await AuthAPI.login(email, password);
```

---

# 🚀 Scaling Your API Layer

As the app grows, you can add:

### 🔁 Automatic Token Refresh

* Detect 401
* Refresh token
* Retry failed request

### 📡 Request Retries with Backoff

* Handle flaky networks gracefully

### 🎛 API Versioning

* `/v1/` vs `/v2/`

### 📦 Feature-Based Folder Structure

* Each feature contains its own API module

---

# 💡 Extra Tips & Best Practices

* Never hard-code URLs in components
* Always handle errors (`try/catch`)
* Keep tokens in `httpOnly` cookies if possible (more secure)
* Use environment variables for base URLs
* Log API errors during development
* Use API modules — avoid sprinkling axios everywhere

---

# ❌ Common Mistakes to Avoid

* ❌ Importing Axios directly in components (hard to maintain)
* ❌ Not using interceptors for tokens
* ❌ Forgetting to check for network errors
* ❌ Hardcoding URLs all over the codebase
* ❌ Mixing API logic inside UI components

---

# 🎉 Final Thoughts

By structuring your API layer the right way and using a properly configured Axios instance, your React application becomes:

* More maintainable
* Easier to scale
* Cleaner to read
* Simpler to debug
* Ready for real-world production challenges

If you'd like, I can also generate for you:

* A **fetch-based** API client
* A **fully typed TypeScript version**
* A **React hook (useApi)** wrapper
* A **refresh token implementation**
* A **complete folder structure template**

Just say the word!
