<script lang="ts">
	const requirements: string[] = [
		'Overread must be by a physician trained in International Criteria',
		'Machine interpretation alone does not satisfy FHSAA requirements',
		'Abnormal findings must trigger a defined referral pathway',
		"Documentation must be retained in the athlete's file",
		'Overread required before first-time participation in interscholastic sports',
		'Prior ECGs within 2 years may be accepted with valid overread on record'
	];
</script>

<section class="compliance" aria-labelledby="compliance-heading">
	<div class="compliance-inner">
		<div class="compliance-content">
			<div class="compliance-eyebrow">
				<span class="eyebrow-dot" aria-hidden="true"></span>
				<span>COMPLIANCE REQUIREMENT</span>
			</div>

			<h2 id="compliance-heading" class="compliance-title">
				Not All ECG Readers Qualify.<br class="desktop-break" />
				Here's What the FHSAA Requires
			</h2>

			<p class="compliance-body">
				The FHSAA has adopted the International Criteria as its official ECG interpretation standard
				through its Sports Medicine Advisory Committee. Your school must ensure every ECG is
				overread by a qualified physician — or the screen doesn't count.
			</p>

			<p class="compliance-body compliance-body-spaced">
				Cardea 20/20 is the only ECG device that integrates the International Consensus Criteria
				directly into its algorithm — the global gold standard developed specifically for athlete
				cardiac screening.
			</p>

			<blockquote class="compliance-quote">
				“Your school nurse, general practitioner, or team physician cannot serve as the overreader
				unless they have specific training in the International Criteria. Cardea 20/20 connects your
				school to certified physician overreaders so your program is fully compliant from day one.”
			</blockquote>
		</div>

		<div class="compliance-panel">
			<div class="criteria-pill">
				<span class="stars-badge" aria-hidden="true">
					{#each [0, 1, 2] as star (star)}
						<svg width="11" height="11" viewBox="0 0 24 24" fill="#16a34a">
							<path
								d="M12 2.4l2.92 5.91 6.53.95-4.73 4.61 1.12 6.51L12 17.3l-5.84 3.08 1.12-6.51-4.73-4.61 6.53-.95L12 2.4Z"
							/>
						</svg>
					{/each}
				</span>
				<span class="criteria-text">International Criteria for ECG Interpretation in Athletes</span>
			</div>

			<ul class="requirements-list">
				{#each requirements as item (item)}
					<li class="requirement-card">
						<span class="check-icon" aria-hidden="true">
							<svg width="18" height="18" viewBox="0 0 20 20" fill="none">
								<circle cx="10" cy="10" r="9" fill="#22c55e" />
								<path
									d="M6.2 10.2L8.7 12.7L13.8 7.5"
									stroke="#05233f"
									stroke-width="2"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</span>
						<span class="requirement-text">{item}</span>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</section>

<style>
	.compliance {
		background-color: #02152b;
		color: #ffffff;
		padding: clamp(4rem, 7vw, 6rem) 1.5rem;
	}

	.compliance-inner {
		max-width: 1260px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 588px);
		align-items: center;
		gap: clamp(2.5rem, 6vw, 5.5rem);
	}

	.compliance-content {
		max-width: 560px;
	}

	.compliance-eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: #e6edf5;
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

	.compliance-title {
		margin: 0;
		color: #ffffff;
		font-size: clamp(1.9rem, 2.9vw, 2.45rem);
		font-weight: 700;
		line-height: 1.2;
		letter-spacing: -0.02em;
	}

	.compliance-body {
		margin: 1.5rem 0 0;
		color: #cfd9e6;
		font-size: clamp(0.95rem, 1.04vw, 1.01rem);
		font-weight: 400;
		line-height: 1.68;
	}

	.compliance-body-spaced {
		margin-top: 1.4rem;
	}

	.compliance-quote {
		margin: 2.75rem 0 0;
		padding: 0;
		color: #bfd0e2;
		font-size: clamp(0.94rem, 1.02vw, 1rem);
		font-style: italic;
		font-weight: 400;
		line-height: 1.68;
	}

	.compliance-panel {
		background-color: rgba(5, 32, 62, 0.52);
		border: 1px solid rgba(125, 168, 224, 0.08);
		border-radius: 16px;
		padding: clamp(1.35rem, 2.4vw, 1.85rem);
	}

	.criteria-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
		padding: 0.42rem 1.05rem 0.42rem 0.42rem;
		border-radius: 9999px;
		background-color: #020e1d;
		border: 1px solid rgba(125, 168, 224, 0.12);
		margin-bottom: 1.35rem;
		max-width: 100%;
	}

	.stars-badge {
		display: inline-flex;
		align-items: center;
		gap: 0.15rem;
		padding: 0.35rem 0.55rem;
		border-radius: 9999px;
		background-color: #e0fbe7;
		flex-shrink: 0;
	}

	.criteria-text {
		color: #f1f5fa;
		font-size: 0.84rem;
		font-weight: 500;
		line-height: 1.25;
	}

	.requirements-list {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 0.72rem;
	}

	.requirement-card {
		display: flex;
		align-items: flex-start;
		gap: 0.75rem;
		padding: 1rem 1.2rem;
		border-radius: 12px;
		background-color: rgba(11, 41, 74, 0.72);
		border: 1px solid rgba(125, 168, 224, 0.08);
	}

	.check-icon {
		display: inline-flex;
		flex-shrink: 0;
		margin-top: 0.12rem;
	}

	.requirement-text {
		color: #e8eef6;
		font-size: 0.9375rem;
		font-weight: 400;
		line-height: 1.5;
	}

	@media (max-width: 960px) {
		.compliance-inner {
			grid-template-columns: 1fr;
			gap: 2.5rem;
		}

		.compliance-content {
			max-width: 680px;
		}

		.compliance-quote {
			margin-top: 1.85rem;
		}

		.desktop-break {
			display: none;
		}
	}

	@media (max-width: 520px) {
		.criteria-pill {
			border-radius: 14px;
			padding: 0.55rem 0.75rem;
			align-items: flex-start;
		}
	}
</style>
