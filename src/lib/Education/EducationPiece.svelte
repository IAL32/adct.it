<script>
	export let location;
	export let logo;
	export let alt;
	export let degree;
	export let name;
</script>

<div>
	<p class="education-entry">
		<img class="brand-logo" {alt} src={`/img/${logo}`} />
		{degree} @ {name}, <span class="education-dates">{location}</span>
	</p>
</div>
