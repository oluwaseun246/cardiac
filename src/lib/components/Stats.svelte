<script lang="ts">
	interface StatItem {
		value: string;
		label: string;
	}

	const stats: StatItem[] = [
		{
			value: '1 in 300',
			label: 'youth have an undetected cardiac condition'
		},
		{
			value: '80%',
			label: 'Of SCA cases in athletes death is the first symptom'
		},
		{
			value: '93%',
			label: 'Sensitivity for detecting cardiac abnormality ECG'
		},
		{
			value: '20%',
			label: 'Of at-risk athletes identified by history and physical'
		}
	];
</script>

<section class="stats" aria-label="Key cardiac screening statistics">
	<div class="stats-inner">
		<div class="stats-grid">
			{#each stats as stat (stat.value)}
				<div class="stat-cell">
					<p class="stat-value">{stat.value}</p>
					<p class="stat-label">{stat.label}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<style>
	.stats {
		background-color: #02152b;
		padding: clamp(1rem, 2.5vw, 1.75rem) 1.5rem clamp(3.5rem, 6vw, 4.75rem);
	}

	.stats-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		border: 1px solid rgba(125, 168, 224, 0.16);
		border-radius: 16px;
		background-color: rgba(6, 28, 54, 0.35);
		overflow: hidden;
	}

	.stat-cell {
		padding: clamp(1.75rem, 3vw, 2.4rem) clamp(1.5rem, 2.4vw, 2.15rem);
		border-right: 1px solid rgba(125, 168, 224, 0.14);
	}

	.stat-cell:last-child {
		border-right: none;
	}

	.stat-value {
		margin: 0;
		color: #ffffff;
		font-size: clamp(2rem, 3vw, 2.6rem);
		font-weight: 600;
		line-height: 1.1;
		letter-spacing: -0.02em;
	}

	.stat-label {
		margin: 0.7rem 0 0;
		max-width: 220px;
		color: #bcc8d8;
		font-size: clamp(0.9rem, 1vw, 0.96rem);
		font-weight: 400;
		line-height: 1.5;
	}

	@media (max-width: 960px) {
		.stats-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.stat-cell:nth-child(2n) {
			border-right: none;
		}

		.stat-cell:nth-child(-n + 2) {
			border-bottom: 1px solid rgba(125, 168, 224, 0.14);
		}
	}

	@media (max-width: 540px) {
		.stats-grid {
			grid-template-columns: 1fr;
		}

		.stat-cell {
			border-right: none;
			border-bottom: 1px solid rgba(125, 168, 224, 0.14);
		}

		.stat-cell:last-child {
			border-bottom: none;
		}
	}
</style>
