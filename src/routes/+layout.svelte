<script>
	import './styles.css';
</script>

<div class="app">
	<main>
		<slot />
	</main>
</div>

<style>
	.app {
		min-height: 100vh;
	}

	main {
		width: 100%;
		max-width: 1040px;
		margin: 0 auto;
		padding: 40px 24px 64px;
	}
</style>
