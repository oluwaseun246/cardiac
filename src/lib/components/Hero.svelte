<script lang="ts">
	import alertCard from '#lib/assets/alert.svg';
	import bloodStatsCard from '#lib/assets/blood_stats.svg';
	import heartRateCard from '#lib/assets/heart_rate.svg';
	import heroIllustration from '#lib/assets/hero_illus.svg';
	import medicationCard from '#lib/assets/medication.svg';
	import starIcon from '#lib/assets/star_icon.svg';

	interface Props {
		primaryHref?: string;
		secondaryHref?: string;
		onPrimaryClick?: (event: MouseEvent) => void;
		onSecondaryClick?: (event: MouseEvent) => void;
	}

	let {
		primaryHref = '#screening',
		secondaryHref = '#how-it-works',
		onPrimaryClick,
		onSecondaryClick
	}: Props = $props();

	const tintedCells = [
		{ col: 7, row: 1 },
		{ col: 15, row: 2 },
		{ col: 18, row: 1 },
		{ col: 5, row: 3 },
		{ col: 20, row: 3 },
		{ col: 16, row: 4 },
		{ col: 9, row: 5 },
		{ col: 12, row: 2 }
	];
</script>

<section class="hero" aria-labelledby="hero-heading">
	<div class="hero-grid-bg" aria-hidden="true">
		<div class="grid-plane">
			{#each tintedCells as cell}
				<span
					class="tinted-cell"
					style:grid-column={cell.col}
					style:grid-row={cell.row}
				></span>
			{/each}
		</div>
	</div>

	<div class="hero-inner">
		<div class="hero-content">
			<div class="hero-badge">
				<img src={starIcon} alt="" width="15" height="15" class="badge-icon" />
				<span>Florida SB 1070 — Second Chance Act Now in Effect</span>
			</div>

			<h1 id="hero-heading" class="hero-title">
				You Have the Power to <span class="accent">Save a</span><br class="desktop-break" />
				<span class="accent">Life</span> Before the Season Starts
			</h1>

			<p class="hero-subtitle">
				Sudden cardiac arrest is the #1 cause of death in student athletes and most had no warning
				signs. A 12-lead ECG before the season is the only way to know.
			</p>

			<div class="hero-actions">
				<a href={primaryHref} class="btn btn-primary" onclick={onPrimaryClick}>
					Bring ECG Screening To My School
				</a>
				<a href={secondaryHref} class="btn btn-secondary" onclick={onSecondaryClick}>
					See How It Works
				</a>
			</div>
		</div>

		<div class="hero-media">
			<img
				src={heroIllustration}
				alt="Physician performing cardiac assessment on a training mannequin with presenting rhythm monitor card showing As - Vp"
				width="717"
				height="393"
				class="hero-illustration"
			/>
		</div>

		<div class="floating-card card-blood" aria-hidden="true">
			<img src={bloodStatsCard} alt="" width="196" height="133" />
		</div>

		<div class="floating-card card-heart" aria-hidden="true">
			<img src={heartRateCard} alt="" width="196" height="133" />
		</div>

		<div class="floating-card card-medication" aria-hidden="true">
			<img src={medicationCard} alt="" width="194" height="57" />
		</div>

		<div class="floating-card card-alert" aria-hidden="true">
			<img src={alertCard} alt="" width="196" height="133" />
		</div>

		<div class="mobile-cards" aria-hidden="true">
			<img src={bloodStatsCard} alt="" width="196" height="133" class="mobile-card" />
			<img src={heartRateCard} alt="" width="196" height="133" class="mobile-card" />
			<img src={alertCard} alt="" width="196" height="133" class="mobile-card" />
			<img src={medicationCard} alt="" width="194" height="57" class="mobile-card mobile-card-pill" />
		</div>
	</div>
</section>

<style>
	.hero {
		position: relative;
		overflow: hidden;
		background-color: #ffffff;
		min-height: calc(100svh - 77px);
		display: flex;
		align-items: center;
		padding: clamp(2.5rem, 6vh, 4.75rem) 1.5rem clamp(2.5rem, 5vh, 4rem);
	}

	.hero-grid-bg {
		position: absolute;
		inset: 0 0 auto 0;
		height: 78%;
		pointer-events: none;
		overflow: hidden;
		-webkit-mask-image: linear-gradient(
			to bottom,
			rgba(0, 0, 0, 0.95) 0%,
			rgba(0, 0, 0, 0.6) 52%,
			rgba(0, 0, 0, 0) 100%
		);
		mask-image: linear-gradient(
			to bottom,
			rgba(0, 0, 0, 0.95) 0%,
			rgba(0, 0, 0, 0.6) 52%,
			rgba(0, 0, 0, 0) 100%
		);
	}

	.grid-plane {
		position: absolute;
		top: 0;
		left: 50%;
		transform: translateX(-50%);
		width: 2048px;
		height: 100%;
		display: grid;
		grid-template-columns: repeat(32, 64px);
		grid-auto-rows: 64px;
		background-image:
			linear-gradient(to right, rgba(15, 22, 46, 0.035) 1px, transparent 1px),
			linear-gradient(to bottom, rgba(15, 22, 46, 0.035) 1px, transparent 1px);
		background-size: 64px 64px;
	}

	.tinted-cell {
		background-color: rgba(212, 224, 238, 0.2);
	}

	.hero-inner {
		position: relative;
		z-index: 1;
		width: 100%;
		max-width: 1360px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	.hero-content {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		max-width: 820px;
	}

	.hero-badge {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		padding: 0.45rem 1.05rem;
		border-radius: 9999px;
		background-color: #e4f4fa;
		border: 1px solid #4bc0e3;
		color: #041e24;
		font-size: clamp(0.75rem, 0.85vw, 0.84rem);
		font-weight: 500;
		line-height: 1.2;
		letter-spacing: -0.005em;
		margin-bottom: 1.4rem;
		white-space: nowrap;
	}

	.badge-icon {
		width: 15px;
		height: 15px;
		flex-shrink: 0;
	}

	.hero-title {
		margin: 0;
		color: #14191f;
		font-size: clamp(2.15rem, 4vw, 3.5rem);
		font-weight: 700;
		line-height: 1.15;
		letter-spacing: -0.025em;
	}

	.hero-title .accent {
		color: #173e68;
	}

	.hero-subtitle {
		margin: 1.25rem 0 0;
		max-width: 615px;
		color: #4f5765;
		font-size: clamp(0.95rem, 1.15vw, 1.1rem);
		font-weight: 400;
		line-height: 1.58;
	}

	.hero-actions {
		margin-top: 1.95rem;
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 0.8rem;
	}

	.btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.875rem 1.85rem;
		border-radius: 9999px;
		font-size: 0.9375rem;
		font-weight: 500;
		line-height: 1.1;
		text-decoration: none;
		cursor: pointer;
		transition:
			background-color 180ms ease,
			border-color 180ms ease,
			color 180ms ease,
			transform 180ms ease,
			box-shadow 180ms ease;
	}

	.btn:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 3px;
	}

	.btn-primary {
		background-color: #173e68;
		border: 1px solid #173e68;
		color: #ffffff;
	}

	.btn-primary:hover {
		background-color: #113052;
		border-color: #113052;
		transform: translateY(-1px);
		box-shadow: 0 8px 20px rgba(23, 62, 104, 0.18);
	}

	.btn-secondary {
		background-color: #ffffff;
		border: 1px solid #14191f;
		color: #14191f;
	}

	.btn-secondary:hover {
		background-color: #f6f8fb;
		transform: translateY(-1px);
		box-shadow: 0 6px 16px rgba(15, 22, 46, 0.08);
	}

	.hero-media {
		margin-top: clamp(2.5rem, 4.5vw, 3.6rem);
		width: 100%;
		max-width: 717px;
		border-radius: 16px;
		overflow: hidden;
	}

	.hero-illustration {
		width: 100%;
		height: auto;
	}

	.floating-card {
		position: absolute;
		pointer-events: none;
		filter: drop-shadow(0 10px 28px rgba(15, 22, 46, 0.05));
		animation: gentle-float 6s ease-in-out infinite;
	}

	.card-blood {
		top: 39%;
		left: clamp(0rem, 2.5vw, 2.2rem);
		width: 196px;
		animation-delay: 0s;
	}

	.card-heart {
		bottom: 4.5%;
		left: clamp(1rem, 4.8vw, 5.2rem);
		width: 196px;
		animation-delay: -1.8s;
	}

	.card-medication {
		top: 34.5%;
		right: clamp(0.5rem, 3.2vw, 3.4rem);
		width: 194px;
		animation-delay: -3.2s;
	}

	.card-alert {
		bottom: 13.5%;
		right: clamp(0.75rem, 4.2vw, 4.6rem);
		width: 196px;
		animation-delay: -4.5s;
	}

	.mobile-cards {
		display: none;
	}

	@keyframes gentle-float {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-6px);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.floating-card {
			animation: none;
		}
	}

	@media (max-width: 1220px) {
		.floating-card {
			width: 164px;
		}

		.card-blood {
			top: 41%;
			left: 0;
		}

		.card-heart {
			bottom: 2%;
			left: 0.5rem;
		}

		.card-medication {
			top: 37%;
			right: 0;
			width: 164px;
		}

		.card-alert {
			bottom: 11%;
			right: 0.5rem;
		}

		.hero-media {
			max-width: 580px;
		}
	}

	@media (max-width: 1080px) {
		.floating-card {
			display: none;
		}

		.mobile-cards {
			margin-top: 2rem;
			display: flex;
			flex-wrap: wrap;
			align-items: center;
			justify-content: center;
			gap: 1rem;
			max-width: 680px;
		}

		.mobile-card {
			width: min(196px, 44vw);
			height: auto;
			filter: drop-shadow(0 8px 20px rgba(15, 22, 46, 0.05));
		}

		.mobile-card-pill {
			width: min(194px, 60vw);
		}
	}

	@media (max-width: 640px) {
		.hero {
			min-height: auto;
			padding: 3.5rem 1.25rem 3rem;
		}

		.hero-badge {
			white-space: normal;
			text-align: center;
			max-width: 100%;
		}

		.desktop-break {
			display: none;
		}

		.hero-actions {
			width: 100%;
			flex-direction: column;
		}

		.btn {
			width: 100%;
			max-width: 320px;
		}
	}
</style>
