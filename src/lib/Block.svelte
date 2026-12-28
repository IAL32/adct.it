<script>
	export let title;
	export let avoidBreak = false;
	export let print = true;

	const class_ = ['block', print ? '' : 'no-print', avoidBreak ? 'print-avoid-break' : '']
		.filter(Boolean)
		.join(' ');
</script>

<section class={class_}>
	<h2 class="part-content-title">{title}</h2>
	<div class="part-content">
		<slot />
	</div>
</section>
