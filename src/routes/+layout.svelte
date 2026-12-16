<script lang="ts">
	import '../app.css';
	import { base } from '$app/paths';
	import { page } from '$app/state';
	import Header from '$lib/components/ui/Header.svelte';
	import SideMenu from '$lib/components/ui/SideMenu.svelte';
	import Footer from '$lib/components/ui/Footer.svelte';

	let { children } = $props();
	const publicRoutes = new Set([
		'/', '/about', '/cases', '/cases/[id]', '/submit', '/feedback', '/privacy', '/policy'
	]);
</script>

<svelte:head>
	{#if base.includes('/pr-preview/') || !publicRoutes.has(page.route.id ?? '')}
		<meta name="robots" content="noindex, nofollow" />
	{/if}
</svelte:head>

<div class="site-shell">
	<Header />
	<SideMenu />
	<div class="site-content">{@render children?.()}</div>
	<Footer />
</div>

<style>
	.site-shell { min-height: 100dvh; display: flex; flex-direction: column; }
	.site-content { flex: 1; min-width: 0; }
</style>
