<script>
	import Icon from '$lib/Icon.svelte';
	import EducationPiece from '$lib/Education/EducationPiece.svelte';
</script>

<!-- Mobile-only header: small avatar inline with the name -->
<div class="mobile-only mobile-header">
	<!-- svelte-ignore a11y-img-redundant-alt -->
	<img
		src="/img/profile_picture.png"
		alt="Photo of Adrian Castro"
		class="mobile-avatar" />
	<div class="mobile-header-text">
		<h1>Adrian Castro</h1>
		<p class="headline">Backend Tech Lead at Specter &middot; Distributed systems, data platforms, APIs</p>
		<small>
			Based in M&uuml;nchen, Germany | Italian (C2), Spanish (C2), English (C1), German (B1),
			French (A2), Portuguese (A2)
		</small>
	</div>
</div>

<div class="about-row">
	<div class="about-main">
		<!-- Desktop-only name + languages (mobile uses .mobile-header above) -->
		<div class="desktop-only about-head">
			<h1>Adrian Castro</h1>
			<p class="headline">Backend Tech Lead at Specter &middot; Distributed systems, data platforms, APIs</p>

			<small>
				Based in M&uuml;nchen, Germany | Italian (C2), Spanish (C2), English (C1), German (B1),
				French (A2), Portuguese (A2)
			</small>
		</div>

		<!-- Print-only education entries: sit below the languages on print -->
		<div class="print-only print-education-list">
			<p class="print-education">
				<img class="brand-logo" alt="TUM" src="/img/icon-tum.png" />
				M.Sc. Data Engineering @ TUM, 2019 – 2022
			</p>
			<p class="print-education">
				<img class="brand-logo" alt="UniMiB" src="/img/icon-unimib.png" />
				B.Sc. Computer Science @ UniMiB, 2016 – 2019
			</p>
		</div>

		<div class="no-print" id="education">
			<EducationPiece
				location="2019 – 2022"
				alt="TUM"
				degree="M.Sc. Data Engineering"
				logo="icon-tum.png"
				name="TUM" />
			<EducationPiece
				location="2016 – 2019"
				alt="UniMiB"
				logo="icon-unimib.png"
				degree="B.Sc. Computer Science"
				name="UniMiB" />
		</div>
	</div>
	<div class="pic desktop-only">
		<!-- svelte-ignore a11y-img-redundant-alt -->
		<img src="/img/profile_picture.png" alt="Photo of Adrian Castro" style="width: 150px" />
		<p>
			<img src="/img/icon-github.png" alt="" class="social-logo" />
			<a href="https://github.com/IAL32" target="_blank" rel="noopener noreferrer"
				aria-label="GitHub: IAL32">IAL32</a>
		</p>
		<p>
			<img src="/img/icon-linkedin.png" alt="" class="social-logo" />
			<a href="https://www.linkedin.com/in/adriandcastrot/" target="_blank" rel="noopener noreferrer"
				aria-label="LinkedIn: adriandcastrot">adriandcastrot</a>
		</p>
		<p>
			<Icon name="envelope" />
			<a href="mailto:me@adct.it">me@adct.it</a>
		</p>
		<p class="print-only">
			<a href="https://adct.it">
				<Icon name="link-45deg" />
				Website
			</a>
		</p>
		<p class="no-print">
			<button type="button" class="link-button" on:click={() => window.print()}>
				<Icon name="printer" />
				Print this page
			</button>
		</p>
	</div>
</div>

<!-- Mobile-only contact bar: horizontal icon row, placed after the header+education -->
<div class="mobile-only mobile-contacts">
	<a href="https://github.com/IAL32" target="_blank" rel="noopener noreferrer" aria-label="GitHub: IAL32">
		<img src="/img/icon-github.png" alt="" class="social-logo" />
	</a>
	<a href="https://www.linkedin.com/in/adriandcastrot/" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn: adriandcastrot">
		<img src="/img/icon-linkedin.png" alt="" class="social-logo" />
	</a>
	<a href="mailto:me@adct.it" aria-label="Email me@adct.it"><Icon name="envelope" /></a>
	<button type="button" class="link-button" aria-label="Print this page" on:click={() => window.print()}>
		<Icon name="printer" />
	</button>
</div>
