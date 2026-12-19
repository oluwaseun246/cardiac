<script lang="ts">
	import { onMount } from 'svelte';
	import thumbnail from '#lib/assets/blog_img.svg';

	interface Video {
		thumbTitle: string;
		duration: string;
		title: string;
		description: string;
	}

	const videos: Video[] = [
		{
			thumbTitle: 'Unboxing & Device Setup',
			duration: '4.20',
			title: 'Unboxing & Device Setup',
			description: 'Get Cardea 20/20 ready to screen in minutes. No technical background needed.'
		},
		{
			thumbTitle: 'Performing Your First ECG',
			duration: '4.20',
			title: 'Performing Your First ECG',
			description:
				'Step-by-step electrode placement and recording walkthrough with a student athlete.'
		},
		{
			thumbTitle: 'Submitting for WWPF Overread',
			duration: '4.20',
			title: 'Submitting for WWPF Overread',
			description:
				'Upload ECGs, track status, and receive results through the Who We Play For portal.'
		},
		{
			thumbTitle: 'Reading Your Results',
			duration: '4.20',
			title: 'Reading Your Results',
			description:
				'How to understand overread reports and what to do with each result category.'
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
		const card = trackEl.querySelector<HTMLElement>('.video-card');
		const gap = Number.parseFloat(getComputedStyle(trackEl).columnGap || '24');
		trackEl.scrollBy({
			left: direction * ((card?.offsetWidth ?? 400) + gap),
			behavior: 'smooth'
		});
	}

	onMount(() => {
		updateScrollState();
		window.addEventListener('resize', updateScrollState);
		return () => window.removeEventListener('resize', updateScrollState);
	});
</script>

<section class="training" aria-labelledby="training-heading">
	<div class="training-header">
		<div class="training-eyebrow">
			<span class="eyebrow-dot" aria-hidden="true"></span>
			<span>TRAINING RESOURCES</span>
		</div>
		<h2 id="training-heading" class="training-title">Watch Once. Screen with Confidence.</h2>
		<p class="training-subtitle">
			Our training videos are short and built for real athletic staff — not cardiologists.
		</p>
	</div>

	<div class="track-wrap">
		<div class="video-track" bind:this={trackEl} onscroll={updateScrollState}>
			{#each videos as video (video.title)}
				<article class="video-card">
					<button type="button" class="thumb" aria-label={`Play video: ${video.title}`}>
						<img src={thumbnail} alt="" width="372" height="237" loading="lazy" />
						<span class="thumb-shade" aria-hidden="true"></span>
						<span class="play" aria-hidden="true">
							<svg width="18" height="18" viewBox="0 0 18 18" fill="none">
								<path d="M5 3.2L14.2 9L5 14.8V3.2Z" fill="currentColor" />
							</svg>
						</span>
						<span class="thumb-title">{video.thumbTitle}</span>
						<span class="thumb-duration">{video.duration}</span>
					</button>

					<h3 class="video-title">{video.title}</h3>
					<p class="video-description">{video.description}</p>
				</article>
			{/each}
		</div>
	</div>

	<div class="nav-controls" aria-label="Scroll videos">
		<button
			type="button"
			class="arrow-btn"
			aria-label="Previous videos"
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
			aria-label="Next videos"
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
</section>

<style>
	.training {
		background-color: #ffffff;
		padding: clamp(4rem, 7vw, 5.75rem) 0 clamp(3.5rem, 6vw, 5rem);
		overflow: hidden;
	}

	.training-header {
		max-width: 760px;
		margin: 0 auto clamp(2.5rem, 5vw, 3.75rem);
		padding: 0 1.5rem;
		text-align: center;
	}

	.training-eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: #14191f;
		font-size: 0.8125rem;
		font-weight: 500;
		letter-spacing: 0.055em;
		line-height: 1.2;
		margin-bottom: 1.05rem;
	}

	.eyebrow-dot {
		width: 8px;
		height: 8px;
		border-radius: 9999px;
		background-color: #1bb3e8;
		flex-shrink: 0;
	}

	.training-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.1vw, 2.75rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.training-subtitle {
		margin: 1.25rem auto 0;
		max-width: 520px;
		color: #4a5361;
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		line-height: 1.7;
	}

	.track-wrap {
		max-width: 1260px;
		margin: 0 auto;
		padding-left: 1.5rem;
	}

	.video-track {
		display: flex;
		gap: 1.5rem;
		overflow-x: auto;
		scroll-snap-type: x mandatory;
		scroll-behavior: smooth;
		padding: 2px 1.5rem 2px 0;
		scrollbar-width: none;
	}

	.video-track::-webkit-scrollbar {
		display: none;
	}

	.video-card {
		flex: 0 0 clamp(280px, 30vw, 385px);
		scroll-snap-align: start;
		border: 1px solid #e8ecf1;
		border-radius: 16px;
		padding: 0.5rem 0.5rem 1.75rem;
		background-color: #ffffff;
	}

	.thumb {
		position: relative;
		display: block;
		width: 100%;
		padding: 0;
		border: none;
		border-radius: 12px;
		overflow: hidden;
		cursor: pointer;
		background-color: #303035;
		color: #ffffff;
		text-align: left;
		aspect-ratio: 372 / 237;
	}

	.thumb img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.thumb-shade {
		position: absolute;
		inset: 0;
		background: linear-gradient(to bottom, transparent 55%, rgba(0, 0, 0, 0.9) 100%);
	}

	.play {
		position: absolute;
		top: 50%;
		left: 50%;
		width: 36px;
		height: 36px;
		margin: -18px 0 0 -18px;
		border-radius: 9999px;
		background-color: rgba(255, 255, 255, 0.35);
		backdrop-filter: blur(4px);
		display: flex;
		align-items: center;
		justify-content: center;
		transition: background-color 150ms ease;
	}

	.thumb:hover .play {
		background-color: rgba(255, 255, 255, 0.55);
	}

	.thumb:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 2px;
	}

	.thumb-title {
		position: absolute;
		left: 1rem;
		bottom: 1rem;
		max-width: 60%;
		font-size: clamp(1.05rem, 1.4vw, 1.3rem);
		font-weight: 600;
		line-height: 1.25;
	}

	.thumb-duration {
		position: absolute;
		right: 1rem;
		bottom: 0.7rem;
		font-size: 0.8rem;
	}

	.video-title {
		margin: 1.5rem 1rem 0;
		color: #0b0f19;
		font-size: 1.05rem;
		font-weight: 600;
		line-height: 1.3;
	}

	.video-description {
		margin: 0.85rem 1rem 0;
		color: #4a5361;
		font-size: 0.95rem;
		line-height: 1.65;
	}

	.nav-controls {
		max-width: 1260px;
		margin: 1.75rem auto 0;
		padding: 0 1.5rem;
		display: flex;
		justify-content: flex-end;
		gap: 0.6rem;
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
</style>
