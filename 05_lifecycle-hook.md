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
  <!-- parent component -->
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
  <!-- child component -->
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
  * 부모 컴포넌트의 setup - 부모 컴포넌트의 onBeforeMount - 자식 컴포넌트의 setup - 자식 컴포넌트의 onBeforeMount - 자식 컴포넌트의 onMounted - 부모컴포넌트의 onMounted 순으로 출력됨

```
setup
onBeforeMount null
{Child} : setup
{Child} : onBeforeMount
{Child} : onMounted
onMounted hello stranger 👋
```

## Updating

- `<template></template>`에 `message` 변수를 렌더링 하지 않고 `vue devtools`에서 해당 변수를(`message`) 변경하려고 하면 `onBeforeUpdate()`, `onUpdate()` 메서드가 호출이 되지 않는다.
 * => 다음과 같이 `<template></template>`내 에 `{{ message }}`를 렌더링을 해주고 `vue devtools`에서 해당 변수를(`message`) 변경해주면 메서드가 호출이 된다.

```vue

<template>
  <div class="container py-4">
    <p ref="messageEl">{{ message }}</p>
  </div>
</template>

<script setup>
import { onBeforeUpdate, onUpdated, ref } from 'vue';

const message = ref("");

const messageEl = ref(null);

onBeforeUpdate(() => {
  console.log("onBeforeUpdate", messageEl.value.textContent);
});
onUpdated(() => {
  console.log("onUpdated", messageEl.value.textContent);
});
</script>
```

- console 결과 : `onBeforeUpdate()`, `onUpdated()` 두 메서드의 차이점을 알기 위해서 콘솔에 DOM의 textContent로 비교하면 다음과 같다.

```javascript
onBeforeUpdate(() => {
  console.log("onBeforeUpdate", messageEl.value.textContent); // onBeforeUpdate 
});
onUpdated(() => {
  console.log("onUpdated", messageEl.value.textContent); // onUpdated blahblah~~~~~
});
```

## Destruction

```vue
<template>
  <!-- parent component -->
  <div class="container py-4">
    <button type="button" @click="visible = !visible">Toggle</button>
    <lifecycle-child v-if="visible"></lifecycle-child>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import LifecycleChild from "./LifecycleChild.vue";

const visible = ref(false);
</script>
```

```vue
<template>
  <!-- child component -->
  <div class="card">
    <div class="card-header">
      Life cycle Child
      <input ref="inputEl" type="text">
    </div>
  </div>
</template>

<script setup>
import { onBeforeMount, onBeforeUnmount, onMounted, onUnmounted, ref } from 'vue';

const inputEl = ref(null);

onBeforeMount(() => {
  console.log("{Child} : onBeforeMount");
});
onMounted(() => {
  console.log("{Child} : onMounted");
});
onBeforeUnmount(() => {
  console.log("{Child} : onBeforeUnmount", inputEl.value);
});
onUnmounted(() => {
  console.log("{Child} : onUnmounted", inputEl.value);
});
</script>
```

- console결과 : 위의 예제에서 부모컴포넌트에 있는 toggle 버튼을 클릭하면 다음과 같은 콘솔이 뜨고 이후 한 번 더 클릭하면 `onBeforeUnmount()`, `onUnmounted()` 두 메서드가 차례로 호출된다.

```
{Child} : onBeforeMount
{Child} : onMounted
{Child} : onBeforeUnmount   <input type="text">
{Child} : onUnmounted   null
```