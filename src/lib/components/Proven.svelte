<script lang="ts">
	interface ProvenStat {
		value: string;
		label: string;
	}

	const stats: ProvenStat[] = [
		{ value: '450,000+', label: 'Total youth hearts screened' },
		{ value: '1,000+', label: 'Athletic programs screened' },
		{ value: '500+', label: 'Potential lives saved' }
	];
</script>

<section class="proven" aria-labelledby="proven-heading">
	<div class="proven-inner">
		<h2 id="proven-heading" class="proven-title">Proven at Scale. Trusted Since 2007.</h2>
		<p class="proven-subtitle">
			WWPF's official ECG device is the Cardea 20/20. Their screenings have identified thousands of
			at-risk youth nationwide.
		</p>

		<dl class="proven-grid">
			{#each stats as stat (stat.label)}
				<div class="proven-cell">
					<dt class="proven-label">{stat.label}</dt>
					<dd class="proven-value">{stat.value}</dd>
				</div>
			{/each}
		</dl>
	</div>
</section>

<style>
	.proven {
		background-color: #061a33;
		padding: clamp(3.5rem, 6vw, 5rem) 1.5rem clamp(3.5rem, 6vw, 5rem);
	}

	.proven-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.proven-title {
		margin: 0;
		color: #ffffff;
		font-size: clamp(1.9rem, 3vw, 2.5rem);
		font-weight: 700;
		line-height: 1.18;
		letter-spacing: -0.025em;
	}

	.proven-subtitle {
		margin: 1rem 0 0;
		color: #d2dce8;
		font-size: clamp(0.92rem, 1.05vw, 1rem);
		font-weight: 400;
		line-height: 1.6;
		letter-spacing: 0.02em;
	}

	.proven-grid {
		margin: clamp(2.5rem, 4.5vw, 3.75rem) 0 0;
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		border: 1px solid rgba(125, 168, 224, 0.14);
		border-radius: 16px;
		background-color: #031b3a;
		overflow: hidden;
	}

	.proven-cell {
		display: flex;
		flex-direction: column-reverse;
		justify-content: flex-end;
		padding: clamp(1.75rem, 3vw, 2.4rem) clamp(1.5rem, 2.4vw, 1.5rem);
		border-right: 1px solid rgba(125, 168, 224, 0.12);
	}

	.proven-cell:last-child {
		border-right: none;
	}

	.proven-value {
		margin: 0;
		color: #ffffff;
		font-size: clamp(2rem, 3vw, 2.6rem);
		font-weight: 600;
		line-height: 1.1;
		letter-spacing: -0.02em;
	}

	.proven-label {
		margin: 0.6rem 0 0;
		color: #bcc8d8;
		font-size: clamp(0.9rem, 1vw, 1rem);
		font-weight: 400;
		line-height: 1.5;
	}

	@media (max-width: 720px) {
		.proven-grid {
			grid-template-columns: 1fr;
		}

		.proven-cell {
			border-right: none;
			border-bottom: 1px solid rgba(125, 168, 224, 0.12);
		}

		.proven-cell:last-child {
			border-bottom: none;
		}
	}
</style>
