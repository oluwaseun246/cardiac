<script lang="ts">
	interface OutcomeRow {
		label: string;
		value: string;
		width: string;
		color: string;
	}

	const outcomeRows: OutcomeRow[] = [
		{ label: '0 - 10 min', value: '55%', width: '50%', color: '#9de63c' },
		{ label: '0 - 10 min', value: '55%', width: '40%', color: '#22c55e' },
		{ label: '0 - 10 min', value: '55%', width: '24%', color: '#b83da8' }
	];

	const teamStats = [
		{ value: '48', label: 'Team Members' },
		{ value: '4,238', label: 'Team Members' },
		{ value: '48', label: 'Team Members' }
	];
</script>

<section class="performance" aria-labelledby="performance-heading">
	<div class="performance-inner">
		<header class="intro">
			<h2 id="performance-heading" class="intro-title">
				Elite Programs Are Covered. <span class="cyan">Youth Programs Are Not</span>
			</h2>
			<p class="intro-subtitle">
				The NFL, NBA, and every major college conference already screen their athletes with Cardea
				20/20. But middle and high schools where the risk is just as real — have largely been left
				behind. Until now.
			</p>
		</header>

		<div class="metric-pills">
			<div class="metric-pill">
				<span class="pill-label">FHSAA Compliance</span>
				<span class="pill-value">96%</span>
				<span class="score-dots" aria-hidden="true">
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot"></span>
				</span>
			</div>

			<div class="metric-pill">
				<span class="pill-label">Detection Sensitivity</span>
				<span class="pill-value">92%</span>
				<span class="score-dots" aria-hidden="true">
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot filled"></span>
					<span class="dot"></span>
				</span>
			</div>
		</div>

		<div class="hero-statement">
			<h3 class="statement-title">
				Performance
				<svg
					class="pulse-icon"
					width="62"
					height="46"
					viewBox="0 0 64 46"
					fill="none"
					aria-hidden="true"
				>
					<path
						d="M2 25H13L18 7L26 39L34 17L40 28L46 21L51 25"
						stroke="#05c3f0"
						stroke-width="4.5"
						stroke-linecap="round"
						stroke-linejoin="round"
					/>
					<circle cx="55.5" cy="25" r="5.5" fill="#05c3f0" />
				</svg>
				you can<br class="desktop-break" />
				measure, outcomes that<br class="desktop-break" />
				matter to you.
			</h3>
		</div>

		<div class="showcase-grid">
			<!-- Left stacked card -->
			<div class="stack-wrap card-outcomes-wrap">
				<div class="card-stack-layer layer-2" aria-hidden="true"></div>
				<div class="card-stack-layer layer-1" aria-hidden="true"></div>
				<div class="glass-card card-outcomes">
					<p class="card-heading">Screening Outcomes by Category</p>

					<div class="outcome-list">
						{#each outcomeRows as row, i (i)}
							<div class="outcome-row">
								<div class="outcome-meta">
									<span>{row.label}</span>
									<span class="outcome-percent">{row.value}</span>
								</div>
								<div class="outcome-track">
									<div
										class="outcome-fill"
										style:width={row.width}
										style:background-color={row.color}
									></div>
								</div>
							</div>
						{/each}
					</div>
				</div>
			</div>

			<!-- Center copy + Clinical Team card -->
			<div class="center-column">
				<p class="statement-body">
					At least <span class="cyan">16 million U.S.</span> youth participate in middle and high
					school sports. At the 1-in-300 risk rate, over
					<span class="cyan">53,000 young athletes</span> are walking around with an undetected
					cardiac condition right now.
				</p>

				<div class="stack-wrap card-team-wrap">
					<div class="card-stack-layer layer-2" aria-hidden="true"></div>
					<div class="card-stack-layer layer-1" aria-hidden="true"></div>
					<div class="glass-card card-team">
						<div class="team-header">
							<span class="team-badge" aria-hidden="true">CT</span>
							<span class="team-title">Clinical Team</span>
						</div>

						<div class="team-stats">
							{#each teamStats as stat, i (i)}
								<div class="team-stat">
									<span class="team-value">{stat.value}</span>
									<span class="team-label">
										<svg
											width="11"
											height="11"
											viewBox="0 0 24 24"
											fill="#05c3f0"
											aria-hidden="true"
										>
											<path
												d="M12 21s-6.7-4.35-9.33-8.1C.82 10.22 1.88 6.4 5.2 5.25c2.02-.7 4.2-.1 5.6 1.45L12 8.05l1.2-1.35c1.4-1.55 3.58-2.15 5.6-1.45 3.32 1.15 4.38 4.97 2.53 7.65C18.7 16.65 12 21 12 21Z"
											/>
										</svg>
										{stat.label}
									</span>
								</div>
							{/each}
						</div>
					</div>
				</div>
			</div>

			<!-- Right Athlete ECG Score card -->
			<div class="glass-card card-athlete">
				<div class="athlete-header">
					<div class="athlete-info">
						<div class="athlete-avatar" aria-hidden="true">JM</div>
						<div>
							<p class="micro-label">ATHLETIC</p>
							<p class="athlete-name">Jake Martinez, 16</p>
						</div>
					</div>

					<div class="athlete-score">
						<div class="score-meta">
							<p class="micro-label">ECG SCORE</p>
							<span class="score-dots" aria-hidden="true">
								<span class="dot filled"></span>
								<span class="dot filled"></span>
								<span class="dot filled"></span>
								<span class="dot filled"></span>
								<span class="dot"></span>
							</span>
						</div>
						<span class="score-big">96%</span>
					</div>
				</div>

				<div class="chart-area">
					<div class="chart-grid" aria-hidden="true">
						<span></span>
						<span></span>
						<span></span>
					</div>

					<div class="chart-bars">
						<div class="bar-group">
							<div class="bar bar-lime">
								<span class="bar-value">80%</span>
							</div>
							<span class="bar-label">60 days</span>
						</div>

						<div class="bar-group">
							<div class="bar bar-teal">
								<div class="bar-top-row">
									<span class="bar-value">98%</span>
									<span class="bar-delta">+18%</span>
								</div>
							</div>
							<span class="bar-label">7 days</span>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<style>
	.performance {
		position: relative;
		overflow: hidden;
		background-color: #02152b;
		background-image: radial-gradient(
			ellipse 70% 55% at 50% 58%,
			rgba(18, 66, 122, 0.22),
			transparent 72%
		);
		color: #ffffff;
		padding: clamp(4rem, 7vw, 5.75rem) 1.5rem clamp(3.75rem, 6.5vw, 5.25rem);
	}

	.performance-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.cyan {
		color: #05c3f0;
	}

	/* Top Intro */
	.intro {
		max-width: 820px;
	}

	.intro-title {
		margin: 0;
		font-size: clamp(1.75rem, 2.75vw, 2.4rem);
		font-weight: 700;
		line-height: 1.2;
		letter-spacing: -0.02em;
	}

	.intro-subtitle {
		margin: 1rem 0 0;
		max-width: 675px;
		color: #cfd9e6;
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		font-weight: 400;
		line-height: 1.65;
	}

	/* Compliance Pills */
	.metric-pills {
		margin-top: clamp(3rem, 5.5vw, 4.75rem);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 1.25rem;
	}

	.metric-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.7rem;
		padding: 0.55rem 1.25rem;
		border-radius: 9999px;
		background-color: rgba(6, 28, 54, 0.72);
		border: 1px solid rgba(125, 168, 224, 0.24);
		font-size: 0.875rem;
		line-height: 1.2;
	}

	.pill-label {
		color: #d6e0ec;
		font-weight: 400;
	}

	.pill-value {
		color: #ffffff;
		font-weight: 600;
	}

	.score-dots {
		display: inline-flex;
		align-items: center;
		gap: 0.25rem;
	}

	.dot {
		width: 8px;
		height: 8px;
		border-radius: 9999px;
		border: 1.5px solid #05c3f0;
		background-color: transparent;
	}

	.dot.filled {
		background-color: #05c3f0;
	}

	/* Center Statement */
	.hero-statement {
		margin-top: clamp(2.5rem, 4.2vw, 3.25rem);
		text-align: center;
	}

	.statement-title {
		margin: 0 auto;
		max-width: 780px;
		font-size: clamp(2.1rem, 4.1vw, 3.5rem);
		font-weight: 700;
		line-height: 1.15;
		letter-spacing: -0.025em;
		color: #ffffff;
	}

	.pulse-icon {
		display: inline-block;
		vertical-align: -0.14em;
		width: clamp(42px, 4.4vw, 62px);
		height: auto;
		margin: 0 0.2rem;
	}

	/* Showcase Grid */
	.showcase-grid {
		margin-top: clamp(1rem, 2.5vw, 1.5rem);
		display: grid;
		grid-template-columns: minmax(250px, 290px) minmax(0, 1fr) minmax(280px, 316px);
		align-items: start;
		gap: clamp(1.75rem, 3vw, 2.5rem);
	}

	.stack-wrap {
		position: relative;
		padding-bottom: 18px;
	}

	.card-stack-layer {
		position: absolute;
		border-radius: 12px;
		background-color: rgba(4, 24, 48, 0.72);
		border: 1px solid rgba(112, 154, 210, 0.16);
	}

	.layer-1 {
		left: 8px;
		right: 8px;
		bottom: 9px;
		height: 36px;
	}

	.layer-2 {
		left: 16px;
		right: 16px;
		bottom: 0;
		height: 36px;
		opacity: 0.7;
	}

	.glass-card {
		position: relative;
		z-index: 2;
		border-radius: 12px;
		background: linear-gradient(180deg, rgba(10, 32, 60, 0.94) 0%, rgba(5, 22, 46, 0.96) 100%);
		border: 1px solid rgba(125, 168, 224, 0.22);
		box-shadow: 0 18px 40px rgba(0, 0, 0, 0.25);
	}

	/* Left Outcomes Card */
	.card-outcomes-wrap {
		margin-top: -1.5rem;
	}

	.card-outcomes {
		padding: 1.25rem 1.25rem 1.35rem;
	}

	.card-heading {
		margin: 0 0 1.35rem;
		font-size: 0.9375rem;
		font-weight: 600;
		color: #f4f7fb;
	}

	.outcome-list {
		display: flex;
		flex-direction: column;
		gap: 1.05rem;
	}

	.outcome-meta {
		display: flex;
		align-items: center;
		justify-content: space-between;
		font-size: 0.8125rem;
		color: #e2e9f3;
		margin-bottom: 0.45rem;
	}

	.outcome-percent {
		font-weight: 500;
	}

	.outcome-track {
		width: 100%;
		height: 3px;
		border-radius: 9999px;
		background-color: rgba(255, 255, 255, 0.14);
		overflow: hidden;
	}

	.outcome-fill {
		height: 100%;
		border-radius: 9999px;
	}

	/* Center Column */
	.center-column {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		padding-top: 0.75rem;
	}

	.statement-body {
		margin: 0;
		max-width: 470px;
		color: #dce5f0;
		font-size: clamp(0.98rem, 1.15vw, 1.1rem);
		font-weight: 400;
		line-height: 1.68;
	}

	.card-team-wrap {
		margin-top: clamp(2rem, 3.5vw, 2.85rem);
		width: 100%;
		max-width: 300px;
	}

	.card-team {
		padding: 1rem 1.1rem 1.15rem;
		text-align: left;
	}

	.team-header {
		display: flex;
		align-items: center;
		gap: 0.55rem;
		margin-bottom: 1rem;
	}

	.team-badge {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 24px;
		height: 24px;
		border-radius: 6px;
		background-color: #417fd8;
		color: #ffffff;
		font-size: 0.65rem;
		font-weight: 700;
		letter-spacing: 0.02em;
	}

	.team-title {
		font-size: 0.8125rem;
		font-weight: 500;
		color: #eef3f9;
	}

	.team-stats {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 0.5rem;
	}

	.team-stat {
		display: flex;
		flex-direction: column;
		gap: 0.35rem;
	}

	.team-value {
		font-size: 0.95rem;
		font-weight: 600;
		color: #ffffff;
		line-height: 1.1;
	}

	.team-label {
		display: inline-flex;
		align-items: center;
		gap: 0.25rem;
		font-size: 0.66rem;
		color: #a4b5cb;
		white-space: nowrap;
	}

	/* Right Athlete Card */
	.card-athlete {
		margin-top: 2rem;
		padding: 0.9rem 1rem 1rem;
	}

	.athlete-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding-bottom: 0.85rem;
		border-bottom: 1px solid rgba(125, 168, 224, 0.14);
	}

	.athlete-info {
		display: flex;
		align-items: center;
		gap: 0.55rem;
		min-width: 0;
	}

	.athlete-avatar {
		width: 32px;
		height: 32px;
		border-radius: 7px;
		background: linear-gradient(135deg, #d7b299 0%, #8f5b3c 100%);
		color: #ffffff;
		font-size: 0.72rem;
		font-weight: 700;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.micro-label {
		margin: 0;
		font-size: 0.52rem;
		font-weight: 600;
		letter-spacing: 0.06em;
		color: #8fa3bc;
		line-height: 1.2;
	}

	.athlete-name {
		margin: 0.15rem 0 0;
		font-size: 0.76rem;
		font-weight: 500;
		color: #f3f7fc;
		white-space: nowrap;
	}

	.athlete-score {
		display: flex;
		align-items: center;
		gap: 0.45rem;
		flex-shrink: 0;
	}

	.score-meta {
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		gap: 0.2rem;
	}

	.score-meta .dot {
		width: 6.5px;
		height: 6.5px;
	}

	.score-big {
		font-size: 1.45rem;
		font-weight: 600;
		color: #ffffff;
		line-height: 1;
		letter-spacing: -0.02em;
	}

	.chart-area {
		position: relative;
		margin-top: 0.9rem;
		height: 140px;
		display: flex;
		align-items: flex-end;
	}

	.chart-grid {
		position: absolute;
		inset: 0 0 22px 0;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		pointer-events: none;
	}

	.chart-grid span {
		display: block;
		width: 100%;
		border-top: 1px solid rgba(125, 168, 224, 0.12);
	}

	.chart-bars {
		position: relative;
		z-index: 1;
		width: 100%;
		height: 100%;
		display: flex;
		align-items: flex-end;
		justify-content: space-around;
		padding: 0 0.75rem;
	}

	.bar-group {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.4rem;
		height: 100%;
		justify-content: flex-end;
	}

	.bar {
		width: 68px;
		border-radius: 6px 6px 3px 3px;
		padding: 0.4rem 0.45rem;
		box-sizing: border-box;
		display: flex;
		align-items: flex-start;
	}

	.bar-lime {
		height: 64px;
		background-color: #ddf883;
	}

	.bar-teal {
		height: 82px;
		background-color: #0ad8cc;
	}

	.bar-top-row {
		width: 100%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.25rem;
	}

	.bar-value {
		font-size: 0.68rem;
		font-weight: 700;
		color: #072227;
		line-height: 1;
	}

	.bar-delta {
		padding: 0.14rem 0.3rem;
		border-radius: 9999px;
		background-color: rgba(7, 34, 39, 0.2);
		color: #072227;
		font-size: 0.56rem;
		font-weight: 700;
		line-height: 1;
	}

	.bar-label {
		font-size: 0.68rem;
		color: #9cb0c8;
	}

	@media (max-width: 1060px) {
		.showcase-grid {
			grid-template-columns: 1fr 1fr;
			gap: 2rem;
		}

		.center-column {
			grid-column: 1 / -1;
			order: -1;
			padding-top: 0;
		}

		.card-outcomes-wrap,
		.card-athlete {
			margin-top: 0;
		}
	}

	@media (max-width: 680px) {
		.desktop-break {
			display: none;
		}

		.showcase-grid {
			grid-template-columns: 1fr;
		}

		.card-outcomes-wrap,
		.card-athlete,
		.card-team-wrap {
			max-width: 360px;
			width: 100%;
			margin: 0 auto;
		}
	}
</style>
