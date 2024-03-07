# script setup 적용하기

## `defineProps()`, `defineEmits()` 메서드 적용

## `defineExpose()` 메서드 적용

## `<script></script>`, `<script setup></script>` 함께 사용

- `inheritAttr`은 스크립트 셋업 함수에서 사용이 안되므로 같이 사용을 해줘야한다.

```vue
<template>
  <!-- MyButton.vue -->
	<div class="p-3 bg-danger">
		<button class="btn btn-primary" type="button" @click="sayHello">
			My Button
		</button>
	</div>
</template>

<script>
export default {
	inheritAttrs: false,
};
</script>

<script setup>
const emit = defineEmits(["click"]);
const sayHello = () => {
	emit("click");
};
</script>
```

## await 사용

  * eslint-plugin-vue (https://eslint.vuejs.org/user-guide/)