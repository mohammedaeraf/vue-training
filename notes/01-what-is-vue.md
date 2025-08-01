# 🟢 Introduction to Vue.js — With Comparison to React and Angular

---

## 🌐 What is Vue.js?

**Vue.js** is an open-source front-end JavaScript framework for building **user interfaces (UI)** and **single-page applications (SPA)**.

- 📌 Pronounced as "**view**"
- 🛠 Created by **Evan You** in 2014
- ⚡️ Designed to be **progressive**: start small and scale up
- 🧩 Focuses on **the view layer only** (just like React)
- 🧠 Offers both **Options API** and **Composition API** (new in Vue 3)

---

## 🧠 Why Use Vue.js?

- ✅ Easy to learn — especially for beginners
- ✅ Lightweight and fast
- ✅ Reactive data-binding
- ✅ Built-in features like transitions, directives, and computed properties
- ✅ Excellent official documentation
- ✅ Strong community and ecosystem (Vue Router, Pinia, Nuxt)

---

## 📊 Vue.js vs React vs Angular — A Comparison

| Feature / Aspect    | **Vue.js**                     | **React.js**                   | **Angular**                             |
| ------------------- | ------------------------------ | ------------------------------ | --------------------------------------- |
| Created By          | Evan You (ex-Google)           | Facebook (Meta)                | Google                                  |
| Initial Release     | 2014                           | 2013                           | 2010                                    |
| Architecture        | MVVM / View Layer              | View Layer (with JSX)          | Full-fledged MVC framework              |
| Type                | Framework                      | Library                        | Framework                               |
| Language            | JavaScript (supports TS)       | JavaScript (strong TS support) | TypeScript (by default)                 |
| Learning Curve      | Easy                           | Moderate                       | Steep                                   |
| Syntax Style        | HTML + CSS + JS in `.vue` file | JSX inside JavaScript          | Separate HTML, CSS, TypeScript files    |
| State Management    | Pinia (formerly Vuex)          | Redux, Zustand, Context API    | Built-in with RxJS and services         |
| Routing             | Vue Router                     | React Router                   | Angular Router                          |
| Mobile Support      | NativeScript, Quasar           | React Native                   | Ionic with Angular                      |
| Best For            | SPAs, dashboards, quick UIs    | Complex UI, large-scale SPAs   | Enterprise-level apps                   |
| Performance (Vue 3) | High (uses VDOM)               | High (uses VDOM)               | Slightly heavier due to DI and features |

---

## 🔧 Example: Basic Vue 3 Syntax (vs React)

### Vue

```vue
<template>
  <h1>Hello {{ name }}</h1>
</template>

<script setup>
import { ref } from "vue";
const name = ref("World");
</script>
```

### React (JSX)

```jsx
import React, { useState } from "react";

function App() {
  const [name, setName] = useState("World");
  return <h1>Hello {name}</h1>;
}
```

> 🧠 Vue uses a `.vue` file with HTML-style template and `<script setup>`, while React uses JSX syntax.

---

## 🎯 When to Choose Vue

Choose Vue if:

- You want to learn a framework that's **beginner-friendly**
- You like using **HTML templates** instead of JSX
- You need a **simple-to-medium complexity project**
- You're building SPAs, dashboards, admin panels, etc.
- You’re using **Nuxt** for SSR/static sites (Vue equivalent of Next.js)

---

## 🚀 Popular Companies Using Vue

- Alibaba
- Xiaomi
- GitLab
- Behance (Adobe)
- Laravel ecosystem

---

## 🧩 Summary

| Feature       | Vue 3 Offers                          |
| ------------- | ------------------------------------- |
| Simple syntax | Familiar HTML/CSS with Vue directives |
| Reusability   | Components, slots, props              |
| Reactivity    | `ref`, `reactive`, computed           |
| Composition   | Composition API (modular code logic)  |
| Tooling       | Vite, Vue CLI, DevTools               |

---

## 📚 What Next?

Now that you know **what Vue is and how it compares**, you can move on to:

- Setting up your first Vue project (with Vite)
- Understanding Vue's reactivity system
- Learning about props, events, and lifecycle hooks
- Exploring Vue Router and Pinia
