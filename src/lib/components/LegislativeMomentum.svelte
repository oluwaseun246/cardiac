<script lang="ts">
	import courtIcon from '#lib/assets/court_icon.svg';
	import lawIcon from '#lib/assets/law_icon.svg';
	import notesIcon from '#lib/assets/notes_icon.svg';
	import shieldIcon from '#lib/assets/shield_icon.svg';

	interface MomentumCard {
		title: string;
		description: string;
		icon: string;
		iconBg: string;
	}

	const cards: MomentumCard[] = [
		{
			title: 'Florida SB 1070 "Second Chance Act"',
			description:
				"The nation's first law requiring ECG screening as part of the pre-participation physical for high school athletes. Mandate takes effect for the 2026–27 school year. Schools must comply or face restriction on student athletic participation.",
			icon: courtIcon,
			iconBg: '#d3ecef'
		},
		{
			title: 'Texas — HB 76 "Cody Stephens Act"',
			description:
				'ECG added as an opt-in option on the mandatory UIL pre-participation physical form. The Cody Stephens Foundation screens 15,000+ athletes per year through free community events. More schools adopting annually.',
			icon: notesIcon,
			iconBg: '#e9c2f5'
		},
		{
			title: 'Pennsylvania, Tennessee, NY & More',
			description:
				"Pennsylvania's \"Peyton's Law,\" Tennessee's Smart Heart Act, and New York legislation have all passed. More states have pending bills. What starts as awareness becomes mandate. Don't wait to be compliant — be a leader.",
			icon: lawIcon,
			iconBg: '#ccf8c6'
		},
		{
			title: 'Duty of Care & Liability Protection',
			description:
				'Schools that proactively implement a documented ECG screening program demonstrate duty of care — reducing institutional exposure and protecting athletic directors and staff if a cardiac event occurs on campus or on the field.',
			icon: shieldIcon,
			iconBg: '#fadcd3'
		}
	];
</script>

<section class="momentum" aria-labelledby="momentum-heading">
	<div class="momentum-inner">
		<header class="momentum-header">
			<div class="momentum-eyebrow">
				<span class="eyebrow-dot" aria-hidden="true"></span>
				<span>LEGISLATIVE MOMENTUM</span>
			</div>

			<h2 id="momentum-heading" class="momentum-title">
				States Are Requiring It.<br />
				Is Your School Ready?
			</h2>

			<p class="momentum-subtitle">
				Florida is leading the nation. A growing wave of legislation is building state by state
			</p>
		</header>

		<div class="cards-grid">
			{#each cards as card (card.title)}
				<article class="momentum-card">
					<div class="icon-badge" style:background-color={card.iconBg} aria-hidden="true">
						<img src={card.icon} alt="" width="24" height="24" />
					</div>

					<h3 class="card-title">{card.title}</h3>
					<p class="card-description">{card.description}</p>
				</article>
			{/each}
		</div>
	</div>
</section>

<style>
	.momentum {
		background-color: #ffffff;
		padding: clamp(4rem, 7vw, 6rem) 1.5rem;
	}

	.momentum-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.momentum-header {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		max-width: 680px;
		margin: 0 auto clamp(2.75rem, 4.8vw, 4rem);
	}

	.momentum-eyebrow {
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

	.momentum-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.2vw, 2.75rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.momentum-subtitle {
		margin: 1.15rem 0 0;
		max-width: 490px;
		color: #454d5c;
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		font-weight: 400;
		line-height: 1.58;
	}

	.cards-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 1.25rem;
	}

	.momentum-card {
		background-color: #f6f9fb;
		border-radius: 14px;
		padding: 1.6rem 1.45rem 2rem;
		display: flex;
		flex-direction: column;
		transition:
			transform 200ms ease,
			box-shadow 200ms ease;
	}

	.momentum-card:hover {
		transform: translateY(-3px);
		box-shadow: 0 10px 26px rgba(15, 22, 46, 0.06);
	}

	.icon-badge {
		width: 48px;
		height: 48px;
		border-radius: 12px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.icon-badge img {
		width: 24px;
		height: 24px;
	}

	.card-title {
		margin: 2.35rem 0 0;
		color: #0b0f19;
		font-size: 1.04rem;
		font-weight: 600;
		line-height: 1.38;
		letter-spacing: -0.01em;
	}

	.card-description {
		margin: 0.9rem 0 0;
		color: #464e5c;
		font-size: 0.89rem;
		font-weight: 400;
		line-height: 1.64;
	}

	@media (max-width: 1024px) {
		.cards-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}

	@media (max-width: 600px) {
		.cards-grid {
			grid-template-columns: 1fr;
		}

		.card-title {
			margin-top: 1.75rem;
		}
	}
</style>
