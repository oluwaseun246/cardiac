<script lang="ts">
	import whyIllus from '#lib/assets/why_illus.svg';
</script>

<section class="why-section" aria-labelledby="why-heading">
	<div class="why-inner">
		<div class="why-content">
			<div class="why-eyebrow">
				<span class="eyebrow-dot" aria-hidden="true"></span>
				<span>WHY THIS MATTERS</span>
			</div>

			<h2 id="why-heading" class="why-title">His Name Was Chance Gainer.</h2>

			<p class="why-body">
				Chance was an 18-year-old star football player at Port St. Joe High School in Florida. On a
				Friday night in September 2024, he collapsed on the field during a game. He was rushed to
				the hospital — and that evening, his family received the devastating news. Chance had an
				undiagnosed heart condition. He had just celebrated his 18th birthday.
			</p>

			<p class="why-highlight">No symptoms. No warning. No second chance.</p>

			<p class="why-context">
				Chance's story — and others like it led directly to Florida passing SB 1070 in 2025: the
				nation's first law requiring ECG screening for high school athletes.
			</p>

			<div class="why-act">
				<p class="act-title">Florida SB 1070 — "The Second Chance Act"</p>
				<p class="act-meta">
					Signed by Gov. Ron DeSantis. Law effective July 1, 2025. Mandate takes effect 2026–2027
					school year. Named in honor of Chance Gainer.
				</p>
			</div>
		</div>

		<div class="why-media">
			<img
				src={whyIllus}
				alt="Portrait of a student athlete"
				width="513"
				height="509"
				class="why-image"
				loading="lazy"
			/>

			<div class="stat-card">
				<p class="stat-value">80%</p>
				<p class="stat-caption">of student athletes who die from SCA show no prior symptoms</p>
			</div>
		</div>
	</div>
</section>

<style>
	.why-section {
		background-color: #ffffff;
		padding: clamp(3.5rem, 6.5vw, 5.5rem) 1.5rem;
	}

	.why-inner {
		max-width: 1260px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: minmax(0, 1.12fr) minmax(0, 513px);
		align-items: center;
		gap: clamp(2.5rem, 6vw, 6.25rem);
	}

	.why-content {
		max-width: 610px;
	}

	.why-eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		color: #14191f;
		font-size: 0.8125rem;
		font-weight: 500;
		letter-spacing: 0.055em;
		line-height: 1.2;
		margin-bottom: 1.1rem;
	}

	.eyebrow-dot {
		width: 8px;
		height: 8px;
		border-radius: 9999px;
		background-color: #1bb3e8;
		flex-shrink: 0;
	}

	.why-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.1vw, 2.65rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.why-body {
		margin: 1.5rem 0 0;
		color: #1f2530;
		font-size: clamp(0.96rem, 1.08vw, 1.04rem);
		font-weight: 400;
		line-height: 1.66;
	}

	.why-highlight {
		margin: 1.5rem 0 0;
		color: #14191f;
		font-size: clamp(0.96rem, 1.08vw, 1.04rem);
		font-weight: 500;
		line-height: 1.55;
	}

	.why-context {
		margin: 1.5rem 0 0;
		color: #3d4452;
		font-size: clamp(0.95rem, 1.05vw, 1.02rem);
		font-weight: 400;
		line-height: 1.62;
	}

	.why-act {
		margin-top: 2.35rem;
	}

	.act-title {
		margin: 0;
		color: #090c75;
		font-size: clamp(0.98rem, 1.1vw, 1.06rem);
		font-weight: 500;
		line-height: 1.4;
	}

	.act-meta {
		margin: 0.75rem 0 0;
		color: #1f2530;
		font-size: clamp(0.95rem, 1.05vw, 1.02rem);
		font-style: italic;
		font-weight: 400;
		line-height: 1.6;
	}

	.why-media {
		position: relative;
		width: 100%;
		max-width: 513px;
		justify-self: end;
		border-radius: 16px;
		overflow: hidden;
	}

	.why-image {
		width: 100%;
		height: auto;
		display: block;
	}

	.stat-card {
		position: absolute;
		left: 20px;
		bottom: 20px;
		width: min(290px, calc(100% - 40px));
		padding: 1.25rem 1.4rem;
		border-radius: 12px;
		background-color: #ffffff;
		box-shadow: 0 12px 28px rgba(15, 22, 46, 0.12);
	}

	.stat-value {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(1.55rem, 2.2vw, 1.9rem);
		font-weight: 700;
		line-height: 1.1;
		letter-spacing: -0.02em;
	}

	.stat-caption {
		margin: 0.55rem 0 0;
		color: #4f5765;
		font-size: 0.9375rem;
		font-weight: 400;
		line-height: 1.45;
	}

	@media (max-width: 960px) {
		.why-inner {
			grid-template-columns: 1fr;
			gap: 2.5rem;
		}

		.why-content {
			max-width: 680px;
		}

		.why-media {
			justify-self: start;
			max-width: 513px;
		}
	}

	@media (max-width: 480px) {
		.stat-card {
			left: 14px;
			bottom: 14px;
			width: calc(100% - 28px);
			padding: 1rem 1.15rem;
		}
	}
</style>
