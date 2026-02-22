<script lang="ts">
	import type { PageProps } from './$types';

	import { Canvas } from '@threlte/core';
	import Wisp from '$lib/Wisp.svelte';

	let { data }: PageProps = $props();
</script>

<div class="frame">
	<Canvas>
		<Wisp />
	</Canvas>
</div>

<style>
	.frame {
		width: 100%;
		height: 100vh;
		background-color: red;
	}
</style>
