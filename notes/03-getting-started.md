# 🟢 **Intro Tutorial on Vue 3**

---

## 🛠️ 1. Prerequisites

Before you begin, make sure you have the following installed:

- **Node.js** (Recommended: v18+)
  - Download: https://nodejs.org/
- **VS Code** (Recommended IDE)
- **Terminal** (Command Prompt / Git Bash / VS Code Terminal)

---

## 🚀 2. Install Vue CLI (Optional for Vite projects)

> For a quick Vue 3 setup, you can use **Vite** instead of Vue CLI (Vue CLI is now legacy).

### 🔹 Install Vite (recommended way):
```bash
npm create vite@latest
```

- When prompted:
  - **Project name**: `vue3-intro`
  - **Framework**: `Vue`
  - **Variant**: `JavaScript` or `TypeScript` (pick JS for now)

Then:
```bash
cd vue3-intro
npm install
npm run dev
```

✔ Your app will run at `http://localhost:5173`

---

## 📂 3. Project Folder Structure (Vite + Vue 3)

```plaintext
vue3-intro/
├── index.html
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.vue
│   └── main.js
├── package.json
├── vite.config.js
```

---

## 📘 4. Understanding `App.vue`

This is your root Vue component.

```vue
<!-- src/App.vue -->
<template>
  <h1>Welcome to Vue 3</h1>
  <MyMessage />
</template>

<script>
import MyMessage from './components/MyMessage.vue'

export default {
  components: {
    MyMessage
  }
}
</script>
```

---

## 🧩 5. Create Your First Component

Create a file `src/components/MyMessage.vue`:

```vue
<template>
  <div>
    <p>This is a custom Vue 3 component!</p>
    <button @click="count++">Clicked {{ count }} times</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
</script>

<style scoped>
p {
  color: #42b983;
  font-weight: bold;
}
</style>
```

---

## ⚙️ 6. Modify `main.js` (Entry Point)

Make sure `src/main.js` looks like this:

```js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

---

## 🧪 7. Run the App

In your terminal:

```bash
npm run dev
```

Open your browser and go to `http://localhost:5173`  
You should see the welcome message and your first Vue component in action.

---

## 📚 8. What You Learned

- How to scaffold a Vue 3 project using Vite
- Vue file structure: `App.vue`, components
- How to create and use a Vue 3 component
- Vue 3 **Composition API** using `<script setup>`
- Basic event binding and reactive state with `ref`
