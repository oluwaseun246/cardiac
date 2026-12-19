<script lang="ts">
	import faqIcon from '#lib/assets/faq_icon.svg';

	interface FaqItem {
		question: string;
		answer: string;
	}

	const items: FaqItem[] = [
		{
			question: 'Does Florida SB 1070 apply to my school, and when?',
			answer:
				'SB 1070 applies to all Florida public high schools with interscholastic athletic programs. The mandate officially takes effect for the 2026–27 school year. Schools are encouraged to begin building their program now — many who wait until the deadline face logistical challenges scheduling screening days before fall sports seasons.'
		},
		{
			question: 'Do we need a nurse, doctor, or medical license on-site to run the screening?',
			answer:
				'No. Cardea 20/20 is designed for athletic staff, not cardiologists. After a short training video, your team can record the ECGs, and board-certified physicians review every result remotely through the overread service.'
		},
		{
			question: "What is an 'overread' and why does it matter for FHSAA compliance?",
			answer:
				'An overread is a review of each recorded ECG by a qualified physician. You upload the ECGs, track their status, and receive results through the Who We Play For portal. That physician review is what turns a recording into a documented screening for compliance purposes.'
		},
		{
			question: "What happens if an athlete's ECG comes back abnormal?",
			answer:
				'The athlete is flagged for follow-up with a physician or cardiologist, who can run further testing to confirm or rule out a condition. An abnormal result is a reason for a closer look, not a diagnosis.'
		},
		{
			question: 'How long does screening take, and how many athletes can we screen in a day?',
			answer:
				'Recording an ECG takes only a few minutes per athlete, so a trained team can screen a full roster in a single session. Throughput depends on how many devices and staff you have on screening day.'
		},
		{
			question: 'Is Cardea 20/20 more accurate than a standard ECG machine?',
			answer:
				'For athletes, yes. Cardea 20/20 is the only ECG device that builds the International Consensus Criteria for athlete screening into its algorithm, which keeps false positives under 2% — compared with 25–30% for standard ECG devices.'
		},
		{
			question: "We're not in Florida. Should we still be thinking about ECG screening?",
			answer:
				'Yes. Sudden cardiac arrest is the leading cause of death in student athletes, and most have no warning signs. Other states are moving on similar legislation, and districts like Katy ISD and Cy-Fair ISD in Texas already screen without a mandate.'
		}
	];

	let openIndex = $state<number | null>(0);

	function toggle(i: number) {
		openIndex = openIndex === i ? null : i;
	}
</script>

<section class="faq" aria-labelledby="faq-heading">
	<div class="faq-inner">
		<div class="faq-intro">
			<img src={faqIcon} alt="" width="40" height="40" />
			<h2 id="faq-heading" class="faq-title">Frequently<br />asked questions</h2>
		</div>

		<ul class="faq-list">
			{#each items as item, i (item.question)}
				<li class={["faq-item", openIndex === i && "open"]}>
					<h3 class="faq-heading-row">
						<button
							type="button"
							class="faq-trigger"
							aria-expanded={openIndex === i}
							aria-controls={`faq-panel-${i}`}
							id={`faq-trigger-${i}`}
							onclick={() => toggle(i)}
						>
							<span class="faq-question">{item.question}</span>
							<span class="faq-toggle" aria-hidden="true">
								<svg width="14" height="14" viewBox="0 0 14 14" fill="none">
									<path d="M2 7H12" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" />
									<path
										class="plus-v"
										d="M7 2V12"
										stroke="currentColor"
										stroke-width="1.6"
										stroke-linecap="round"
									/>
								</svg>
							</span>
						</button>
					</h3>
					<div
						class="faq-panel"
						id={`faq-panel-${i}`}
						role="region"
						aria-labelledby={`faq-trigger-${i}`}
						hidden={openIndex !== i}
					>
						<p>{item.answer}</p>
					</div>
				</li>
			{/each}
		</ul>
	</div>
</section>

<style>
	.faq {
		background-color: #ffffff;
		padding: clamp(3.5rem, 6vw, 5rem) 1.5rem clamp(4rem, 7vw, 6rem);
	}

	.faq-inner {
		max-width: 1260px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
		gap: clamp(2rem, 6vw, 5rem);
		align-items: start;
	}

	.faq-intro img {
		display: block;
		margin-bottom: 1.5rem;
	}

	.faq-title {
		margin: 0;
		color: #0b0f19;
		font-size: clamp(2rem, 3.1vw, 2.75rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.faq-list {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.faq-item {
		border-radius: 16px;
		transition: background-color 150ms ease;
	}

	.faq-item.open {
		background-color: #f6f9fb;
	}

	.faq-heading-row {
		margin: 0;
	}

	.faq-trigger {
		width: 100%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
		padding: 1.9rem 1.45rem;
		border: none;
		background: none;
		color: #0b2a0a;
		font: inherit;
		font-size: clamp(0.98rem, 1.15vw, 1.08rem);
		font-weight: 500;
		line-height: 1.4;
		text-align: left;
		cursor: pointer;
		border-radius: 16px;
	}

	.faq-item.open .faq-trigger {
		padding-bottom: 1.25rem;
	}

	.faq-trigger:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: -2px;
	}

	.faq-toggle {
		flex-shrink: 0;
		width: 32px;
		height: 32px;
		border-radius: 9999px;
		background-color: #061a33;
		color: #ffffff;
		display: inline-flex;
		align-items: center;
		justify-content: center;
	}

	.faq-item.open .plus-v {
		display: none;
	}

	.faq-panel {
		padding: 0 1.45rem 1.75rem;
	}

	.faq-panel p {
		margin: 0;
		color: #2c3440;
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		line-height: 1.7;
	}

	@media (max-width: 860px) {
		.faq-inner {
			grid-template-columns: 1fr;
		}

		.faq-trigger {
			padding: 1.4rem 1rem;
		}

		.faq-panel {
			padding: 0 1rem 1.4rem;
		}
	}
</style>
