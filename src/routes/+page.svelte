<script lang="ts">
	import Approach1TextGeometry from '$lib/components/Approach1TextGeometry.svelte';
</script>

<div class="container">
	<header>
		<h1>3D Nameplate Generator</h1>
		<p class="subtitle">Generate 3D nameplates with custom fonts</p>
	</header>

	<div class="demo">
		<Approach1TextGeometry />
	</div>

	<footer>
		<p>Built with SvelteKit, Three.js, and opentype.js</p>
	</footer>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		background: #0a0a0a;
		color: #fff;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell,
			sans-serif;
	}

	.container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 2rem;
	}

	header {
		text-align: center;
		margin-bottom: 2rem;
		padding-bottom: 1rem;
		border-bottom: 2px solid #333;
	}

	h1 {
		margin: 0 0 0.5rem 0;
		font-size: 2.5rem;
		background: linear-gradient(135deg, #4488ff, #44ff88);
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.subtitle {
		margin: 0;
		color: #888;
		font-size: 1.1rem;
	}

	.demo {
		margin-bottom: 2rem;
	}

	footer {
		text-align: center;
		padding: 1.5rem;
		color: #666;
		border-top: 1px solid #333;
	}

	footer p {
		margin: 0;
	}
</style>
