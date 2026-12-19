<script lang="ts">
	import whyCardeaIllus from '#lib/assets/why_Cadea_illus.svg';
</script>

<section class="why-cardea" aria-labelledby="why-cardea-heading">
	<div class="why-cardea-inner">
		<div class="cardea-media">
			<img
				src={whyCardeaIllus}
				alt="ECG Devices Compared chart showing Cardea 20/20 under 2% false positive rate versus 25 to 30% for standard ECG devices, Kardia (AliveCor), and Welch Allyn ELI 380"
				width="591"
				height="475"
				loading="lazy"
			/>
		</div>

		<div class="cardea-content">
			<div class="cardea-eyebrow">
				<span class="eyebrow-dot" aria-hidden="true"></span>
				<span>WHY CARDEA 20/20</span>
			</div>

			<h2 id="why-cardea-heading" class="cardea-title">
				The Only ECG Built for the Athlete's Hearts
			</h2>

			<p class="cardea-body">
				Standard ECG machines misread athletic hearts. Because athletes develop thicker heart walls
				and unique electrical patterns, generic ECG algorithms generate false positives up to 30% of
				the time — flagging healthy athletes unnecessarily and causing families and schools unneeded
				alarm and follow-up costs.
			</p>

			<p class="cardea-body cardea-body-spaced">
				Cardea 20/20 is the only ECG device that integrates the International Consensus Criteria
				directly into its algorithm — the global gold standard developed specifically for athlete
				cardiac screening.
			</p>

			<blockquote class="cardea-citation">
				<p class="citation-name">Dr. Jonathan A. Drezner, MD</p>
				<p class="citation-role">
					Director, UW Medicine Center for Sports Cardiology; Co-author, International ECG Criteria;
					Team Physician, Seattle Seahawks
				</p>
			</blockquote>
		</div>
	</div>
</section>

<style>
	.why-cardea {
		background-color: #ffffff;
		padding: clamp(3.5rem, 6.5vw, 5.5rem) 1.5rem;
	}

	.why-cardea-inner {
		max-width: 1260px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: minmax(0, 591px) minmax(0, 1fr);
		align-items: center;
		gap: clamp(2.5rem, 5.5vw, 4.75rem);
	}

	.cardea-media {
		width: 100%;
		max-width: 591px;
	}

	.cardea-media img {
		width: 100%;
		height: auto;
		display: block;
	}

	.cardea-content {
		max-width: 580px;
	}

	.cardea-eyebrow {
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

	.cardea-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.1vw, 2.75rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.cardea-body {
		margin: 1.5rem 0 0;
		color: #2c3442;
		font-size: clamp(0.95rem, 1.08vw, 1.04rem);
		font-weight: 400;
		line-height: 1.68;
	}

	.cardea-body-spaced {
		margin-top: 1.45rem;
	}

	.cardea-citation {
		margin: 2rem 0 0;
		padding: 1.15rem 1.4rem;
		background-color: #ecfafd;
		border-left: 3px solid #0b0f19;
	}

	.citation-name {
		margin: 0;
		color: #0b0f19;
		font-size: 1rem;
		font-weight: 600;
		line-height: 1.35;
	}

	.citation-role {
		margin: 0.45rem 0 0;
		color: #2c3442;
		font-size: 0.9rem;
		font-style: italic;
		font-weight: 400;
		line-height: 1.6;
	}

	@media (max-width: 960px) {
		.why-cardea-inner {
			grid-template-columns: 1fr;
			gap: 2.5rem;
		}

		.cardea-media {
			max-width: 591px;
		}

		.cardea-content {
			max-width: 680px;
		}
	}
</style>
