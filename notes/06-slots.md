# 🧩 Vue 3 Tutorial: Using `Slots` in Components

---

## 🎯 What is a Slot?

A **slot** is a placeholder in a child component where the **parent can inject HTML or components**. It's like saying:
🗣️ “Dear child component, render *this* content here!”

---

## 🧪 Example: Basic Slot

### 🔹 Step 1: Create a Reusable Layout Component

**File**: `src/components/Card.vue`

```vue
<template>
  <div class="card">
    <slot /> <!-- Placeholder for content -->
  </div>
</template>

<style scoped>
.card {
  border: 1px solid #ccc;
  padding: 1rem;
  border-radius: 8px;
  background-color: #f9f9f9;
}
</style>
```

---

### 🔹 Step 2: Use the Card Component in Parent

**File**: `src/App.vue`

```vue
<template>
  <Card>
    <h2>This is a slot title</h2>
    <p>This content is passed from the parent!</p>
  </Card>
</template>

<script setup>
import Card from './components/Card.vue'
</script>
```

✔️ This will display your content inside the styled card layout.

---

## 🎯 Named Slots

You can define **multiple placeholders** using named slots.

### 🔹 Card.vue with Named Slots

```vue
<template>
  <div class="card">
    <header>
      <slot name="header" />
    </header>
    <main>
      <slot />
    </main>
    <footer>
      <slot name="footer" />
    </footer>
  </div>
</template>
```

---

### 🔹 App.vue Usage

```vue
<Card>
  <template #header>
    <h3>Header Section</h3>
  </template>

  <p>Main body content</p>

  <template #footer>
    <small>Footer content here</small>
  </template>
</Card>
```

✔️ Each slot block is placed in the corresponding position.

---

## 🧠 Summary

| Type of Slot | Syntax                   | Use Case                      |
| ------------ | ------------------------ | ----------------------------- |
| Default Slot | `<slot />`               | Main content                  |
| Named Slot   | `<slot name="header" />` | Custom sections like headers  |
| Scoped Slot  | `<slot :data="info" />`  | Pass data from child → parent |