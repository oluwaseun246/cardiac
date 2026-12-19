<script lang="ts">
	import { onMount } from 'svelte';

	interface CardStat {
		value: string;
		label: string;
	}

	interface SchoolStory {
		eyebrow: string;
		title: string;
		description: string;
		stats: CardStat[];
	}

	const stories: SchoolStory[] = [
		{
			eyebrow: 'CASE STUDY - TEXAS',
			title: 'Katy Independent School District',
			description:
				'With Cardea 20/20 devices provided through a partnership with Aetna, Katy ISD launched a district-wide screening program. In the first year alone, 20 children were identified as abnormal or high risk — students who might otherwise have played an entire season without knowing.',
			stats: [
				{ value: '1,031', label: 'Youth & staff screened' },
				{ value: '20', label: 'Identified abnormal' },
				{ value: '2023', label: 'Program launched' }
			]
		},
		{
			eyebrow: 'CASE STUDY — TEXAS (LONG-TERM)',
			title: 'Cy-Fair Independent School District',
			description:
				'Cy-Fair ISD has been screening with Cardea 20/20 since 2008 — one of the longest-running school ECG programs in the country. Year after year, their program demonstrates what happens when a school commits to making athlete heart safety a standard part of pre-participation care.',
			stats: [
				{ value: '55,136', label: 'Youth screened in 2023' },
				{ value: '20', label: 'Identified abnormal / high risk' },
				{ value: "Since '08", label: 'Long-standing partner' }
			]
		},
		{
			eyebrow: 'PATIENT STORY — KATY ISD',
			title: "Jacob's Story — Early Detection Saved His Life",
			description:
				"During his Katy ISD screening, Jacob's ECG revealed inverted T-waves. Follow-up imaging confirmed AAOLCA — a rare congenital condition affecting heart blood flow. Jacob underwent successful open-heart surgery in August 2024 and is recovering with a bright prognosis. His family had no idea. His ECG did.",
			stats: [
				{ value: "1 May '24", label: 'Initial ECG flagged' },
				{ value: "Aug '24", label: 'Successful surgery' },
				{ value: 'Today', label: 'Full recovery' }
			]
		},
		{
			eyebrow: 'DISTRICT PROGRAM — FLORIDA',
			title: 'Duval County Public Schools',
			description:
				"Through a partnership with Who We Play For and Simply Healthcare, all 17 Duval County public high schools were equipped with Cardea 20/20 devices — establishing Florida's first athletic trainer-led heart screening program. A model now being replicated statewide.",
			stats: [
				{ value: '1,031', label: 'Youth & staff screened' },
				{ value: '20', label: 'Identified abnormal' },
				{ value: '2023', label: 'Program launched' }
			]
		}
	];

	let trackEl: HTMLDivElement | undefined = $state();
	let canScrollPrev = $state(false);
	let canScrollNext = $state(true);

	function updateScrollState() {
		if (!trackEl) return;
		canScrollPrev = trackEl.scrollLeft > 4;
		canScrollNext = trackEl.scrollLeft + trackEl.clientWidth < trackEl.scrollWidth - 4;
	}

	function scrollByCard(direction: -1 | 1) {
		if (!trackEl) return;
		const card = trackEl.querySelector<HTMLElement>('.story-card');
		const gap = Number.parseFloat(getComputedStyle(trackEl).columnGap || '24');
		const step = (card?.offsetWidth ?? 480) + gap;
		trackEl.scrollBy({ left: direction * step, behavior: 'smooth' });
	}

	onMount(() => {
		updateScrollState();
		window.addEventListener('resize', updateScrollState);
		return () => window.removeEventListener('resize', updateScrollState);
	});
</script>

<section class="schools-section" aria-labelledby="schools-heading">
	<div class="schools-header">
		<h2 id="schools-heading" class="schools-title">
			Schools That Made the Move.<br />
			Lives That Were Changed.
		</h2>

		<div class="nav-controls" aria-label="Scroll stories">
			<button
				type="button"
				class="arrow-btn"
				aria-label="Previous stories"
				disabled={!canScrollPrev}
				onclick={() => scrollByCard(-1)}
			>
				<svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
					<path
						d="M12.5 8H3.5M3.5 8L7.5 4M3.5 8L7.5 12"
						stroke="currentColor"
						stroke-width="1.6"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
				</svg>
			</button>

			<button
				type="button"
				class="arrow-btn"
				aria-label="Next stories"
				disabled={!canScrollNext}
				onclick={() => scrollByCard(1)}
			>
				<svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true">
					<path
						d="M3.5 8H12.5M12.5 8L8.5 4M12.5 8L8.5 12"
						stroke="currentColor"
						stroke-width="1.6"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
				</svg>
			</button>
		</div>
	</div>

	<div class="carousel-track" bind:this={trackEl} onscroll={updateScrollState}>
		{#each stories as story (story.title)}
			<article class="story-card">
				<div class="story-top">
					<p class="story-eyebrow">{story.eyebrow}</p>
					<h3 class="story-title">{story.title}</h3>
					<p class="story-description">{story.description}</p>
				</div>

				<div class="story-stats">
					{#each story.stats as stat (stat.label)}
						<div class="stat-box">
							<p class="stat-value">{stat.value}</p>
							<p class="stat-label">{stat.label}</p>
						</div>
					{/each}
				</div>
			</article>
		{/each}
	</div>
</section>

<style>
	.schools-section {
		background-color: #ffffff;
		padding: clamp(4rem, 7vw, 5.75rem) 0 clamp(4rem, 7vw, 6rem);
		overflow: hidden;
	}

	.schools-header {
		max-width: 1260px;
		margin: 0 auto clamp(2.25rem, 4vw, 3.25rem);
		padding: 0 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
	}

	.schools-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(1.9rem, 3vw, 2.5rem);
		font-weight: 700;
		line-height: 1.18;
		letter-spacing: -0.025em;
	}

	.nav-controls {
		display: flex;
		align-items: center;
		gap: 0.6rem;
		flex-shrink: 0;
	}

	.arrow-btn {
		width: 40px;
		height: 40px;
		border-radius: 9999px;
		border: 1px solid #dde3ec;
		background-color: #ffffff;
		color: #0b0f19;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		cursor: pointer;
		transition:
			background-color 150ms ease,
			border-color 150ms ease,
			color 150ms ease,
			opacity 150ms ease;
	}

	.arrow-btn:hover:not(:disabled) {
		background-color: #f3f6fa;
		border-color: #173e68;
		color: #173e68;
	}

	.arrow-btn:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 2px;
	}

	.arrow-btn:disabled {
		opacity: 0.38;
		cursor: not-allowed;
	}

	.carousel-track {
		display: flex;
		gap: 1.5rem;
		overflow-x: auto;
		scroll-snap-type: x mandatory;
		scroll-behavior: smooth;
		padding-left: max(1.5rem, calc((100% - 1260px) / 2 + 1.5rem));
		padding-right: 1.5rem;
		scroll-padding-left: max(1.5rem, calc((100% - 1260px) / 2 + 1.5rem));
		scrollbar-width: none;
		-ms-overflow-style: none;
	}

	.carousel-track::-webkit-scrollbar {
		display: none;
	}

	.story-card {
		flex: 0 0 clamp(300px, 40vw, 515px);
		scroll-snap-align: start;
		background-color: #02152b;
		border-radius: 14px;
		padding: clamp(1.65rem, 2.5vw, 2.15rem);
		min-height: 410px;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		gap: 2.25rem;
	}

	.story-eyebrow {
		margin: 0;
		color: #2ab3e6;
		font-size: 0.78rem;
		font-weight: 500;
		letter-spacing: 0.055em;
		line-height: 1.2;
		text-transform: uppercase;
	}

	.story-title {
		margin: 0.75rem 0 0;
		color: #ffffff;
		font-size: clamp(1.1rem, 1.35vw, 1.22rem);
		font-weight: 600;
		line-height: 1.3;
		letter-spacing: -0.01em;
	}

	.story-description {
		margin: 1.25rem 0 0;
		color: #d2dce8;
		font-size: 0.94rem;
		font-weight: 400;
		line-height: 1.72;
	}

	.story-stats {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		border: 1px solid rgba(125, 168, 224, 0.12);
		border-radius: 10px;
		background-color: rgba(7, 32, 62, 0.55);
		overflow: hidden;
	}

	.stat-box {
		padding: 0.95rem 0.9rem;
		border-right: 1px solid rgba(125, 168, 224, 0.1);
	}

	.stat-box:last-child {
		border-right: none;
	}

	.stat-value {
		margin: 0;
		color: #2ab3e6;
		font-size: clamp(1.02rem, 1.3vw, 1.22rem);
		font-weight: 600;
		line-height: 1.15;
		letter-spacing: -0.01em;
	}

	.stat-label {
		margin: 0.45rem 0 0;
		color: #a9b8cb;
		font-size: 0.68rem;
		font-weight: 400;
		line-height: 1.35;
	}

	@media (max-width: 640px) {
		.schools-header {
			flex-direction: column;
			align-items: flex-start;
		}

		.story-card {
			flex-basis: min(86vw, 380px);
			min-height: auto;
		}

		.story-stats {
			grid-template-columns: 1fr;
		}

		.stat-box {
			border-right: none;
			border-bottom: 1px solid rgba(125, 168, 224, 0.1);
		}

		.stat-box:last-child {
			border-bottom: none;
		}
	}
</style>
