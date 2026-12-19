<script lang="ts">
	import ComplianceRequirement from '#lib/components/ComplianceRequirement.svelte';
	import Faq from '#lib/components/Faq.svelte';
	import Hero from '#lib/components/Hero.svelte';
	import LaunchSteps from '#lib/components/LaunchSteps.svelte';
	import LegislativeMomentum from '#lib/components/LegislativeMomentum.svelte';
	import Performance from '#lib/components/Performance.svelte';
	import Proven from '#lib/components/Proven.svelte';
	import Programs from '#lib/components/Programs.svelte';
	import SchoolStories from '#lib/components/SchoolStories.svelte';
	import Stats from '#lib/components/Stats.svelte';
	import TrainingResources from '#lib/components/TrainingResources.svelte';
	import WhyCardea from '#lib/components/WhyCardea.svelte';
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
	<WhyCardea />
	<ComplianceRequirement />
	<LaunchSteps />
	<SchoolStories />
	<Proven />
	<TrainingResources />
	<Faq />
</main>
