<script lang="ts">
	import '../app.css';

	const title = 'Adrian David Castro Tenemaya – Backend Tech Lead';
	const description = 'Backend Tech Lead at Specter, based in Munich. Distributed systems, data platforms and APIs.';
	const imageDescription = 'Photo of Adrian Castro';
	// Static site: the prerender host is a placeholder, so the canonical origin is fixed.
	const fullUrl = 'https://adct.it';
	const profilePictureUrl = fullUrl + '/img/profile_picture.png';
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<link rel="canonical" href={fullUrl} />
	<meta name="twitter:card" content="summary" />
	<meta name="twitter:image" content={profilePictureUrl} />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />

	<meta property="og:url" content={fullUrl} />
	<meta property="og:image" content={profilePictureUrl} />
	<meta property="og:image:alt" content={imageDescription} />
	<meta property="og:image:width" content="800" />
	<meta property="og:image:height" content="800" />
	<meta property="og:title" content={title} />
	<meta property="og:site_name" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:type" content="website" />
</svelte:head>

<main>
	<div class="container">
		<slot />
	</div>
</main>
