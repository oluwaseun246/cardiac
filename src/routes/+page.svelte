<script lang="ts">
	import Hero from '#lib/components/Hero.svelte';
	import LegislativeMomentum from '#lib/components/LegislativeMomentum.svelte';
	import Performance from '#lib/components/Performance.svelte';
	import Programs from '#lib/components/Programs.svelte';
	import Stats from '#lib/components/Stats.svelte';
	import WhyThisMatters from '#lib/components/WhyThisMatters.svelte';
</script>

<svelte:head>
	<title>Save a Life Before the Season Starts | 12-Lead ECG Screening</title>
	<meta
		name="description"
		content="Sudden cardiac arrest is the #1 cause of death in student athletes and most had no warning signs. A 12-lead ECG before the season is the only way to know."
	/>
</svelte:head>

<main>
	<Hero />
	<Programs />
	<WhyThisMatters />
	<Performance />
	<Stats />
	<LegislativeMomentum />
</main>
