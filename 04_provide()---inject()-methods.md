# `provide()` / `inject()`

- Prop Drilling : 부모 컴포넌트에서 자식 컴포넌트에게 prop을 전달함. 하지만 부모에서 depth가 깊은 자식 컴포넌트에 prop을 전달해야 한다면 해당 depth가 깊은 자식 컴포넌트와 관련된 중첩된 자식 컴포넌트들이 동일한 prop을 받아야 하는 데 이런 현상을 Prop Drilling이라고 함.
- 이러한 Prop Drilling을 해결할 수 있는 것이 Provide / Inject 라는 것임.

## Usage

- 부모 컴포넌트에서 `provide()` 메서드의 첫 번째 argument는 key 값을, 두 번째 argument는 부모 컴포넌트가 depth가 깊은 자식 컴포넌트에게 전달해줄 변수를 넣어주면 된다.
- 두 번째 argument에 들어가게 될 변수는 반응형(`ref`, `reactive`)이 적용된다. 예를 들면 부모 컴포넌트에서 해당 값이 바뀌면 자식 컴포넌트에도 영향을 받음.

```javascript
import { provide } from "vue";

provide("key", value);
```

- depth가 깊은 자식 컴포넌트가 한참 상위의 부모 컴포넌트로부터 값을 전달 받을 때 `inject()` 메서드를 사용해서 받는다. 첫 번째 argument에 부모 컴포넌트에서 사용한 key 값을 이용해서 받을 수 있음. 
- 자식 컴포넌트에서 해당 key 값을 사용했는데 부모 컴포넌트로부터 받지 못할 수도 있다. 이럴 경우 두 번째 argument에 default 값을 써줄 수 있다.

```javascript
import { inject } from "vue";

const injectedValue01 = inject("key");
const injectedValue02 = inject("key", "default value");
```


## Example 

- `<Root />` - `<TheView />` - `<ProvideInject />` - `<Child />` - `<DeepChild />` 이러한 깊이의 컴포넌트가 있다. `<ProvideInject />`의 컴포넌트의 prop을 `<DeepChild />`에 줘야할 경우를 예로 들어봄.

```vue
<template>
  <!-- ProvideInject Component -->
  <div class="card">
    <header class="card-header">
      <h2>Project / Inject Component</h2>
    </header>
    <div class="card-body">
      <child></child>
    </div>
  </div>
</template>

<script setup>
import { provide, ref } from "vue";
import Child from "./Child.vue";

const staticMessage = "It's static Message";
const message = ref("Message");
const count = ref(10);

provide("static-message", staticMessage);
provide("message", message);
provide("count", count);
</script>
```

```vue
<template>
  <!-- DeepChild Component -->
  <div class="card">
    <header class="card-header">Deep Child Component</header>
    <div class="card-body">
      <p>injected static message : {{ injectedStaticMessage }}</p>
      <p>injected message : {{ injectedMessage }}</p>
      <p>injected count : {{ injectedCount }}</p>
    </div>
  </div>
</template>

<script setup>
import { inject } from "vue";

const injectedStaticMessage = inject("static-message");
const injectedMessage = inject("message");
const injectedCount = inject("count");
</script>
```

## 반응형 데이터를 넘겨줄 때 -1

- 부모 컴포넌트에 사용된 반응형 데이터를 depth가 깊은 자식 컴포넌트에게 `provide()` 메서드로 넘겨줄때 이 데이터를 가공하고 싶으면 부모 컴포넌트에서 가공을 하고 자식 컴포넌트에 provide로 같이 넘겨주는 것이 좋다.

- 부모 컴포넌트(ProvideInject)

```vue
<script setup>
import { provide, ref } from 'vue';

// ProvideInject Component
const message = ref("Message");

/**
 * @param {string} appendText 
 */
const updateMessage = (appendText) => {
  message.value = message.value + appendText;
}

provide("message", {message, updateMessage});
</script>
```

- 자식 컴포넌트(DeepChild)

```vue
<script setup>
// DeepChild Component
import { inject } from 'vue';

const {message, updateMessage} =  inject("message");
updateMessage("🍾");
</script>
```

## 반응형 데이터를 넘겨줄 때 -2

- 아래와 같이 자식 컴포넌트에서 부모 컴포넌트에서 받은 데이터를 가공 할 수 있다. 이걸 변경할 수 없도록 할 때는 부모 컴포넌트에서 `readonly()` 속성을 이용해준다.

- 자식 컴포넌트의 가공 예시

```vue
<script setup>
// DeepChild Component
import { inject } from 'vue';

const {message, updateMessage} = inject("message");
updateMessage("🍾");

message.value = message.value + "aaa";
</script>
```

- 부모 컴포넌트에서 `readonly()` 메서드 적용해주면 자식 컴포넌트에서 가공할 때 console warning이 뜬다.

```vue
<script setup>
import { provide, ref, readonly } from "vue";

const message = ref("message");

// ...

provide("message", {message : readonly(message), updateMessage});
</script>
```

## `<App />`(or `<Root />`) 에서의 적용

- 아래 예시 처럼 `main.js`에 작성하면 `"app-message"` 키값으로 다른 모든 컴포넌트들에 inject 할 수 있음

```javascript
// main.js

app.provide("app-message", "app message 입니당");

// ...
```

```vue
<script setup>
// ProvideInject component
import { inject } from 'vue';

const appMessage = inject("app-message");
</script>
```

- `<App />`에서 활용하는 이유 : vue2에서는 main.js에 다음과 같이 global property로 작성해서 다른 모든 컴포넌트들이 해당 값을 받을 수 있었으나, vue3 setup 함수에서는 컴포넌트 인스턴스에 접근할 수 없음. <br /> 따라서 이러한 경우에 provide() / inject() 메서드를 위와 같이 이용해주면 된다.

```javascript
// main.js

app.config.globalProperties.msg = "hello :D";

// ...
```

```vue
<script setup>
// ProvideInject component 
import { onMounted } from 'vue';

onMounted(() => {
  console.log(this); // undefined (setup 함수에서 컴포넌트 인스턴스에 접근할 수 없음)
});
</script>
```


### Reference 

- [vue3 공식문서 provide / inject](https://vuejs.org/guide/components/provide-inject)
