<script>
	export let position;
	export let logo;
	export let alt;
	export let company;
	export let when;
	export let print = true;
	export let compact = false;

	const class_ = print ? '' : 'no-print';
</script>

{#if compact}
	<div class={`compact-role ${class_}`}>
		<img class="brand-logo" {alt} src={`/img/${logo}`} />
		<span class="compact-text"><b>{position}</b> <span class="company">@ {company}</span></span>
		<span class="when">{when}</span>
	</div>
{:else}
	<div class={`experience-piece ${class_}`}>
		<div class="role-header">
			<h3 class="role-title">
				<img class="brand-logo" {alt} src={`/img/${logo}`} />
				<span>{position}</span>
				<span class="company">@ {company}</span>
			</h3>
			<span class="when">{when}</span>
		</div>
		<slot />
	</div>
{/if}
