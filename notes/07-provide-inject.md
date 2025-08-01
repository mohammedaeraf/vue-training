# 🧬 Vue 3 Tutorial: `provide` and `inject`

---

## 🎯 What is `provide` / `inject`?

* 🔼 `provide()` is used in a **parent or ancestor** component to **offer** a value.
* 🔽 `inject()` is used in a **child or nested descendant** component to **access** that value.

✅ Use this when:

* You want to **share data or services** across deeply nested components.
* You want to **avoid passing props down multiple layers**.

---

## 🧪 Example: Parent Provides, Child Injects

### 🔹 Step 1: Create a Parent Component

**File**: `src/components/Parent.vue`

```vue
<template>
  <div>
    <h2>Parent Component</h2>
    <Child />
  </div>
</template>

<script setup>
import { provide } from 'vue'
import Child from './Child.vue'

const username = 'Aarav'

// Provide value with key 'user'
provide('user', username)
</script>
```

---

### 🔹 Step 2: Create the Child Component

**File**: `src/components/Child.vue`

```vue
<template>
  <p>Injected Username: {{ user }}</p>
</template>

<script setup>
import { inject } from 'vue'

// Inject value provided by ancestor
const user = inject('user')
</script>
```

---

✔️ Output: `Injected Username: Aarav`

---

## 🔁 Deep Nesting Example

Even if there are intermediate components in between, you **don’t need to pass props manually**:

```plaintext
App.vue → Parent.vue → Middle.vue → DeepChild.vue

Only Parent uses `provide()`, DeepChild uses `inject()`
```

---

## 🧠 Optional Default Value

You can provide a **default fallback** if the value wasn’t provided:

```js
const theme = inject('theme', 'light') // If not provided, defaults to 'light'
```

---

## 💡 Advanced Use: Reactive Injection

You can provide a **reactive value** using `ref` or `reactive`.

### Example:

```js
const count = ref(0)
provide('count', count)
```

And in child:

```js
const count = inject('count')
```

✔️ Child will reactively update as `count` changes in the parent.

---

## 🧠 Summary

| Feature               | Used In    | Purpose                                   |
| --------------------- | ---------- | ----------------------------------------- |
| `provide(key, value)` | Ancestor   | Shares data to descendants                |
| `inject(key)`         | Descendant | Accesses provided data                    |
| Avoids prop drilling  | ✅          | No need to pass props through many layers |
