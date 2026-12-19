<script lang="ts">
	import bigTenLogo from '#lib/assets/big_ten_conference_logo.svg';
	import ivyLeagueLogo from '#lib/assets/ivy_league_logo.svg.svg';
	import mlbLogo from '#lib/assets/major_league_baseball_logo.svg.svg';
	import nbaLogo from '#lib/assets/nba_logo.svg.svg';
	import nflLogo from '#lib/assets/nfl_logo.svg';
	import secLogo from '#lib/assets/sec_logo.svg';
	import usSoccerLogo from '#lib/assets/us_soccer_logo.svg';

	interface ProgramLogo {
		name: string;
		src: string;
		width: number;
		height: number;
	}

	const logos: ProgramLogo[] = [
		{ name: 'NBA', src: nbaLogo, width: 56, height: 32 },
		{ name: 'SEC', src: secLogo, width: 36, height: 36 },
		{ name: 'NFL', src: nflLogo, width: 26, height: 36 },
		{ name: 'Major League Baseball', src: mlbLogo, width: 64, height: 36 },
		{ name: 'Ivy League', src: ivyLeagueLogo, width: 79, height: 32 },
		{ name: 'Big Ten Conference', src: bigTenLogo, width: 74, height: 28 },
		{ name: 'U.S. Soccer', src: usSoccerLogo, width: 36, height: 36 }
	];
</script>

<section class="programs" aria-labelledby="programs-heading">
	<div class="programs-inner">
		<p id="programs-heading" class="programs-label">
			Trusted by leading athletic programs, including
		</p>

		<div class="marquee-viewport">
			<div class="marquee-track">
				{#each logos as logo (logo.name)}
					<div class="logo-item">
						<img src={logo.src} alt={logo.name} width={logo.width} height={logo.height} />
					</div>
				{/each}
			</div>

			<div class="marquee-track" aria-hidden="true">
				{#each logos as logo (`dup-${logo.name}`)}
					<div class="logo-item">
						<img src={logo.src} alt="" width={logo.width} height={logo.height} />
					</div>
				{/each}
			</div>
		</div>
	</div>
</section>

<style>
	.programs {
		background-color: #ffffff;
		padding: clamp(2rem, 4vw, 3rem) 1.5rem clamp(3rem, 5vw, 4.25rem);
	}

	.programs-inner {
		max-width: 960px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
	}

	.programs-label {
		margin: 0 0 clamp(1.75rem, 3vw, 2.5rem);
		color: #14191f;
		font-size: clamp(0.95rem, 1.15vw, 1.125rem);
		font-weight: 400;
		line-height: 1.4;
		letter-spacing: -0.005em;
	}

	.marquee-viewport {
		--logo-gap: clamp(3rem, 5.5vw, 5.5rem);
		width: 100%;
		overflow: hidden;
		display: flex;
		user-select: none;
		-webkit-mask-image: linear-gradient(
			to right,
			rgba(0, 0, 0, 0) 0%,
			rgba(0, 0, 0, 0.5) 14%,
			rgba(0, 0, 0, 1) 28%,
			rgba(0, 0, 0, 1) 72%,
			rgba(0, 0, 0, 0.5) 86%,
			rgba(0, 0, 0, 0) 100%
		);
		mask-image: linear-gradient(
			to right,
			rgba(0, 0, 0, 0) 0%,
			rgba(0, 0, 0, 0.5) 14%,
			rgba(0, 0, 0, 1) 28%,
			rgba(0, 0, 0, 1) 72%,
			rgba(0, 0, 0, 0.5) 86%,
			rgba(0, 0, 0, 0) 100%
		);
	}

	.marquee-track {
		display: flex;
		align-items: center;
		flex-shrink: 0;
		gap: var(--logo-gap);
		padding-right: var(--logo-gap);
		animation: marquee-scroll 26s linear infinite;
		will-change: transform;
	}

	.marquee-viewport:hover .marquee-track {
		animation-play-state: paused;
	}

	.logo-item {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.logo-item img {
		height: auto;
		max-height: 36px;
		width: auto;
		object-fit: contain;
	}

	@keyframes marquee-scroll {
		from {
			transform: translateX(0);
		}
		to {
			transform: translateX(-100%);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.marquee-viewport {
			justify-content: center;
			-webkit-mask-image: none;
			mask-image: none;
		}

		.marquee-track {
			animation: none;
			flex-wrap: wrap;
			justify-content: center;
			padding-right: 0;
			min-width: auto;
		}

		.marquee-track[aria-hidden='true'] {
			display: none;
		}
	}
</style>
