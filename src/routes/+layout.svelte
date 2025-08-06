<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Space Tourims Web site</title>
</svelte:head>

{@render children?.()}
