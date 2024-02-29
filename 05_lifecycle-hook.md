# LifeCycle Hook

- Creation(생성) - Mounting(장착) - Updating(변경) - Destruction(소멸)
  * Creation(생성) : beforeCreate, created
  * Mounting(장착) : beforeMount, mounted
  * Updating(변경) : beforeUpdate, updated
  * Destruction(소멸) : beforeUnmount, unmounted

## Creation

- `beforeCreate()`, `created()` 메서드는 setup 함수 내에서 사용하지 않음. 즉 Composition API에서 사용하지 않음. Options API에 있던 기능들임.

```vue
<script>
export default {
  setup() {
    console.log("setup"); // setup
  },
  data : () => (
    {
      thisMessage: "Right Now",
    }
  ),
  beforeCreate() {
    console.log("beforeCreate", this.thisMessage); // beforeCreate undefined
    console.log(this);
  },
  created () {
    console.log("created"); // created
  },
}
</script>
```

## Mounting

```vue
<template>
  <div class="container py-4">
    <input ref="inputRef" type="text" value="hello stranger 👋" />

    <life-cycle-child></life-cycle-child>
  </div>
</template>

<script setup>
import { onBeforeMount, onMounted, ref } from 'vue';
import LifeCycleChild from './LifeCycleChild.vue';

console.log("setup");

const inputRef = ref(null);

onBeforeMount(() => {
  console.log("onBeforeMount", inputRef.value);
});
onMounted(() => {
  console.log("onMounted", inputRef.value.value);
});
</script>
```

```vue
<template>
  <div>
    Life cycle Child
  </div>
</template>

<script setup>
import { onBeforeMount, onMounted } from 'vue';

console.log("{Child} : setup");

onBeforeMount(() => {
  console.log("{Child} : onBeforeMount");
});
onMounted(() => {
  console.log("{Child} : onMounted");
});
</script>
```

- console 결과

```
setup
onBeforeMount null
{Child} : setup
{Child} : onBeforeMount
{Child} : onMounted
onMounted hello stranger 👋
```