<script lang="ts">
	import athletesImg from '#lib/assets/athletes_img.svg';
	import documentIllus from '#lib/assets/document_illus.svg';
	import submitIllus from '#lib/assets/Submit_illus.svg';
</script>

<section class="launch-steps" aria-labelledby="launch-heading">
	<div class="launch-inner">
		<header class="launch-header">
			<div class="launch-eyebrow">
				<span class="eyebrow-dot" aria-hidden="true"></span>
				<span>LEGISLATIVE MOMENTUM</span>
			</div>

			<h2 id="launch-heading" class="launch-title">
				From Decision to Done.<br />
				Your School Can Launch in Days.
			</h2>

			<p class="launch-subtitle">
				Florida is leading the nation. A growing wave of legislation is building state by state
			</p>
		</header>

		<div class="steps-grid">
			<!-- Step 1 -->
			<article class="step-card step-dark">
				<img
					src={athletesImg}
					alt="Basketball player jumping toward the hoop during an indoor game"
					width="403"
					height="536"
					class="step-bg-img"
					loading="lazy"
				/>
				<div class="step-scrim" aria-hidden="true"></div>

				<div class="step-content">
					<span class="step-number">1</span>
					<h3 class="step-title">Screen Your Athletes</h3>
					<p class="step-description">
						Any trained staff member athletic trainer, nurse, or administrator performs each 12-lead
						ECG in under 5 minutes. No medical license required. Cardea 20/20 guides the user
						through the entire process
					</p>
				</div>
			</article>

			<!-- Step 2 -->
			<article class="step-card step-mint">
				<div class="step-content">
					<span class="step-number">2</span>
					<h3 class="step-title">Submit for Expert Overread</h3>
					<p class="step-description">
						ECGs are instantly uploaded and routed to certified sports cardiologists trained in the
						International Criteria. Results come back fast so you're never holding up athlete
						clearance. Every overread is FHSAA-compliant.
					</p>
				</div>

				<div class="step-illustration">
					<img
						src={submitIllus}
						alt=""
						width="294"
						height="179"
						loading="lazy"
						aria-hidden="true"
					/>
				</div>
			</article>

			<!-- Step 3 -->
			<article class="step-card step-blush">
				<div class="step-content">
					<span class="step-number">3</span>
					<h3 class="step-title">Clear. Document. Protect.</h3>
					<p class="step-description">
						Cleared athletes receive digital documentation ready for their FHSAA pre-participation
						file. Flagged findings trigger an immediate referral pathway with clear next steps for
						the athlete, the family
					</p>
				</div>

				<div class="step-illustration">
					<img
						src={documentIllus}
						alt=""
						width="275"
						height="181"
						loading="lazy"
						aria-hidden="true"
					/>
				</div>
			</article>
		</div>
	</div>
</section>

<style>
	.launch-steps {
		background-color: #ffffff;
		padding: clamp(4rem, 7vw, 6rem) 1.5rem;
	}

	.launch-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.launch-header {
		max-width: 780px;
		margin-bottom: clamp(2.5rem, 4.5vw, 3.5rem);
	}

	.launch-eyebrow {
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

	.launch-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.2vw, 2.8rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.launch-subtitle {
		margin: 1.15rem 0 0;
		color: #2c3442;
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		font-weight: 400;
		line-height: 1.58;
	}

	.steps-grid {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
		gap: 1.5rem;
	}

	.step-card {
		position: relative;
		overflow: hidden;
		border-radius: 16px;
		min-height: 520px;
		padding: 2rem 1.85rem;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
	}

	.step-content {
		position: relative;
		z-index: 2;
	}

	.step-number {
		width: 48px;
		height: 48px;
		border-radius: 9999px;
		background-color: #ffffff;
		color: #0b0f19;
		font-size: 1.15rem;
		font-weight: 500;
		line-height: 1;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 1.5rem;
	}

	.step-title {
		margin: 0;
		font-size: clamp(1.25rem, 1.55vw, 1.4rem);
		font-weight: 600;
		line-height: 1.28;
		letter-spacing: -0.015em;
	}

	.step-description {
		margin: 1.1rem 0 0;
		font-size: 0.96rem;
		font-weight: 400;
		line-height: 1.64;
	}

	/* Card 1: Dark Photo */
	.step-dark {
		background-color: #0f110f;
		color: #ffffff;
	}

	.step-bg-img {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: center;
		z-index: 0;
	}

	.step-scrim {
		position: absolute;
		inset: 0;
		z-index: 1;
		background: linear-gradient(
			180deg,
			rgba(8, 10, 8, 0.56) 0%,
			rgba(8, 10, 8, 0.34) 52%,
			rgba(8, 10, 8, 0.14) 100%
		);
	}

	.step-dark .step-title {
		color: #ffffff;
	}

	.step-dark .step-description {
		color: rgba(255, 255, 255, 0.92);
	}

	/* Card 2: Mint */
	.step-mint {
		background-color: #effbf6;
	}

	.step-mint .step-title,
	.step-blush .step-title {
		color: #0b0f19;
	}

	.step-mint .step-description,
	.step-blush .step-description {
		color: #3d4554;
	}

	/* Card 3: Blush */
	.step-blush {
		background-color: #fdf0f4;
	}

	.step-illustration {
		position: relative;
		z-index: 2;
		margin-top: 2rem;
		display: flex;
		justify-content: center;
		align-items: flex-end;
	}

	.step-illustration img {
		width: 100%;
		max-width: 294px;
		height: auto;
	}

	@media (max-width: 1024px) {
		.steps-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.step-card {
			min-height: 460px;
		}
	}

	@media (max-width: 680px) {
		.steps-grid {
			grid-template-columns: 1fr;
		}

		.step-card {
			min-height: 420px;
		}
	}
</style>
