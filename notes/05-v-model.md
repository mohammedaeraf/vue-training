# 🔄 Vue 3 Tutorial: Using `v-model` in Custom Components

---

## 🎯 What is `v-model`?

`v-model` is a shorthand for **binding a value to a child component and listening for updates**.

### ✅ Equivalent to:

```vue
:modelValue="value" @update:modelValue="updateFunction"
```

---

## 🧪 Example: Create a Reusable Input with `v-model`

### 🔹 Step 1: Create a Custom Input Component

**File**: `src/components/CustomInput.vue`

```vue
<template>
  <input
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
    placeholder="Type something..."
  />
</template>

<script setup>
defineProps({
  modelValue: String
})

defineEmits(['update:modelValue'])
</script>
```

---

### 🔹 Step 2: Use `v-model` in the Parent

**File**: `src/App.vue`

```vue
<template>
  <h2>Entered Text: {{ userInput }}</h2>
  <CustomInput v-model="userInput" />
</template>

<script setup>
import { ref } from 'vue'
import CustomInput from './components/CustomInput.vue'

const userInput = ref('')
</script>
```

✔️ Now, `userInput` in the parent is **automatically updated** when the child emits the new value.

---

## 🧠 Why This is Useful

You can use `v-model` to bind:

* Input fields
* Toggle switches
* Custom dropdowns
* Dialog visibility (e.g., `v-model:visible`)
* Form components (multi-field)

---

## 🔁 Advanced: Using a Custom `v-model` Name

You can define custom `v-model` props:

```vue
<template>
  <ToggleSwitch v-model:enabled="isActive" />
</template>
```

In the child component:

```vue
defineProps(['enabled'])
defineEmits(['update:enabled'])
```

---

## ✅ Summary

| Feature             | Explanation                               |
| ------------------- | ----------------------------------------- |
| `v-model`           | 2-way binding between parent ↔️ child     |
| `modelValue`        | Default prop name that `v-model` binds to |
| `update:modelValue` | Event name used to update the value       |
