<script lang="ts">
	import Icon from '$lib/Icon.svelte';

	export let href;
</script>

<a {href} target="_blank" rel="noopener noreferrer">
	<Icon name="link-45deg" />
	<slot />
</a>
