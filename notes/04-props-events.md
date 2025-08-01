# 🧩 Vue 3 Tutorial: **Props & Events**

Props are used to **pass data from parent to child**, while events are used for **child-to-parent communication**.

---

## 📦 1. What are Props?

> Props = **inputs** passed to child components from the parent.

---

### 🔹 Step 1: Create a Child Component

**File**: `src/components/Greeting.vue`

```vue
<template>
  <h2>Hello, {{ name }}!</h2>
</template>

<script setup>
defineProps({
  name: String, // You can also make it required or use a default
});
</script>
```

---

### 🔹 Step 2: Use the Child Component in a Parent

**File**: `src/App.vue`

```vue
<template>
  <Greeting name="Aarav" />
</template>

<script setup>
import Greeting from "./components/Greeting.vue";
</script>
```

✔️ Output: `Hello, Aarav!`

---

## 📢 2. What are Events?

> Events let **child components send messages or trigger actions in parent components**.

---

### 🔹 Step 3: Emit an Event from Child

**File**: `src/components/Counter.vue`

```vue
<template>
  <button @click="handleClick">Click Me</button>
</template>

<script setup>
const emit = defineEmits(["increment"]);

function handleClick() {
  emit("increment", 1); // emit event with value
}
</script>
```

---

### 🔹 Step 4: Listen to Event in Parent

**File**: `src/App.vue`

```vue
<template>
  <h2>Count: {{ count }}</h2>
  <Counter @increment="increaseCount" />
</template>

<script setup>
import { ref } from "vue";
import Counter from "./components/Counter.vue";

const count = ref(0);

function increaseCount(value) {
  count.value += value;
}
</script>
```

✔️ Clicking the button increases the counter in the parent.

---

## 🧠 Summary

| Direction       | Technique     | Example                     |
| --------------- | ------------- | --------------------------- |
| Parent ➡️ Child | `props`       | `<Greeting name="Aarav" />` |
| Child ➡️ Parent | `emit` events | `emit('increment', value)`  |

---

## 📚 Bonus: Typed Props and Emits

```ts
defineProps<{
  name: string;
  age?: number;
}>();

const emit = defineEmits<{
  (e: "increment", value: number): void;
}>();
```
