# template Refs

## `$refs`

- 다음 예제와 같이 `inputEl` DOM에 바로 접근하려면 null이 있는 경우가 있을 수 있음. 이럴때 `$refs`를 사용해서 접근한다. (`$refs.inputEl`)
- 또한 `{{ inputEl === $refs.inputEl }}` 에서 알 수 있듯이 이 경우는 `true`가 나오며 `inputEl`와 `$refs.inputEl`가 같다는 것을 알 수 있음

```vue
<template>
  <div class="container py-4">
    <input ref="inputEl" type="text">
    <p>{{ inputEl }}</p>
    <p v-if="inputEl">{{ inputEl.value }}, {{ $refs.inputEl.value }}, {{ inputEl === $refs.inputEl }}</p>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';

const inputEl = ref(null);

onMounted(() => {
  inputEl.value.value = "Hello Stranger";
  console.log(inputEl.value);
});
</script>
```

## `v-for` 내부 참조

```vue
<template>
  <div class="container py-4">
    <ul>
      <li v-for="fruit in fruits" :key="fruit" ref="itemRefs">{{ fruit }}</li>
    </ul>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref } from 'vue';

const fruits = reactive(["apple", "banana", "carrot", "strawberries"]);

const itemRefs = ref([]);

onMounted(() => {
  itemRefs.value?.forEach((item, index) => {
    console.log(item.textContent);
  });
});
</script>
```

- 위와 아래는 같은 내용 (아래는 함수 바인딩)

```vue
<template>
  <div class="container py-4">
    <ul>
      <li v-for="fruit in fruits" :key="fruit" :ref="el => itemRefs.push(el.textContent)">{{ fruit }}</li>
    </ul>
  </div>
</template>

<script setup>
import { onMounted, reactive, ref } from 'vue';

const fruits = reactive(["apple", "banana", "carrot", "strawberries"]);

const itemRefs = ref([]);

onMounted(() => {
  itemRefs.value?.forEach((item, index) => {
    console.log(item);
  });
});
</script>
```

## 컴포넌트 `ref` 바인딩

- 자식 컴포넌트에도 `ref`를 사용할 수 있다.

```vue
<template>
  <!-- parent component -->
  <div class="container py-4">
    <TemplateRefsChild ref="child"></TemplateRefsChild>
  </div>
</template>

<script>
import { onMounted, reactive, ref } from "vue";
import TemplateRefsChild from "./TemplateRefsChild.vue";

export default {
  components: {
    TemplateRefsChild,
  },
  setup() {
    const child = ref(null);

    onMounted(() => {
      console.log(child.value.message);
      child.value.sayHello();
    });

    return {
      child,
    };
  }
}
</script>
```

```vue
<template>
  <!-- child component -->
  <div>
    Template Refs Child Component
  </div>
</template>

<script>
import { ref } from "vue";

export default {
  setup () {
    const message = ref("hello");

    const sayHello = () => {
      alert(message.value);
    };

    return {
      message, 
      sayHello,
    };
  }
}
</script>
```

## `$parent`

- 자식 컴포넌트에서 부모 컴포넌트의 속성을 가져올 수 있다.

```vue
<template>
  <div>
    Template Refs Child Component

    {{ $parent }}

    <ul>
      <li v-for="fruit in $parent.fruits" :key="fruit">{{ fruit }}</li>
    </ul>
  </div>
</template>
```