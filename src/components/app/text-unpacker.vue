<script lang='ts' setup>
withDefaults(defineProps<{
	text: string;
	className?: string;
	baseWeight?: number;
}>(), {
	className: '',
	baseWeight: 400,
});
</script>

<template>
	<span
		v-for="(char, index) in text"
		:key="index"
		class="font-georama"
		:class="className"
		:style="{ fontWeight: baseWeight }"
	>
		{{ char === ' ' ? '\u00A0' : char }}
	</span>
</template>
