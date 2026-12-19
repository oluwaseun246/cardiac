<script lang="ts">
	import logo from '#lib/assets/logo.svg';

	interface LinkGroup {
		heading: string;
		links: { label: string; href: string }[];
	}

	const groups: LinkGroup[] = [
		{
			heading: 'Cardea SOLO',
			links: [
				{ label: 'For Provider', href: '/' },
				{ label: 'For Patient', href: '/' },
				{ label: 'For Researcher', href: '/' },
				{ label: 'Software Tutorial', href: '/' }
			]
		},
		{
			heading: 'Cardea SOLO',
			links: [
				{ label: 'For Provider', href: '/' },
				{ label: 'For Patient', href: '/' },
				{ label: 'Cardea For School', href: '/' }
			]
		},
		{
			heading: 'Insights',
			links: [
				{ label: 'CI University', href: '/' },
				{ label: 'Case Studies', href: '/' },
				{ label: 'Blog', href: '/' }
			]
		},
		{
			heading: 'Other Pages',
			links: [
				{ label: 'Newsroom', href: '/' },
				{ label: 'Sales Hub', href: '/' },
				{ label: 'Privacy Policy', href: '/' }
			]
		}
	];

	const socials = [
		{
			label: 'Facebook',
			href: '/',
			path: 'M13.5 21v-7.5h2.6l.4-3h-3V8.6c0-.9.3-1.5 1.5-1.5h1.6V4.4c-.3 0-1.2-.1-2.3-.1-2.3 0-3.8 1.4-3.8 3.9v2.3H8v3h2.5V21h3Z'
		},
		{
			label: 'Instagram',
			href: '/',
			path: 'M7.5 3h9A4.5 4.5 0 0 1 21 7.5v9a4.5 4.5 0 0 1-4.5 4.5h-9A4.5 4.5 0 0 1 3 16.5v-9A4.5 4.5 0 0 1 7.5 3Zm0 1.8a2.700 2.700 0 0 0-2.700 2.700v9a2.700 2.700 0 0 0 2.700 2.700h9a2.700 2.700 0 0 0 2.700-2.700v-9a2.700 2.700 0 0 0-2.700-2.700h-9ZM12 7.800a4.200 4.200 0 1 1 0 8.400 4.200 4.200 0 0 1 0-8.400Zm0 1.800a2.400 2.400 0 1 0 0 4.800 2.400 2.400 0 0 0 0-4.800Zm4.500-2.700a1 1 0 1 1 0 2 1 1 0 0 1 0-2Z'
		},
		{
			label: 'LinkedIn',
			href: '/',
			path: 'M6.900 9.500H4v9.500h2.900V9.500ZM5.500 5a1.700 1.700 0 1 0 0 3.400 1.700 1.700 0 0 0 0-3.400ZM19.900 13.600c0-2.600-1.400-4.300-3.700-4.300-1.100 0-2 .6-2.500 1.400V9.500h-2.800V19h2.900v-5c0-1.300.7-2.200 1.800-2.200 1.100 0 1.600.8 1.600 2.100V19h2.700v-5.400Z'
		}
	];
</script>

<footer class="footer" aria-labelledby="footer-heading">
	<div class="footer-inner">
		<div class="cta">
			<h2 id="footer-heading" class="cta-title">Still Not Sure Where to Start? Let's Talk.</h2>
			<div class="cta-side">
				<p class="cta-text">
					Our team works exclusively with schools and athletic programs. We'll walk you through
					Florida SB 1070 compliance, FHSAA requirements, and help you plan a screening day that
					fits your calendar.
				</p>
				<div class="cta-actions">
					<a href="/" class="btn btn-primary">Bring ECG Screening</a>
					<a href="/" class="btn btn-outline">How It Works</a>
				</div>
			</div>
		</div>

		<div class="footer-main">
			<div class="contact">
				<a href="/" class="footer-logo" aria-label="Cardiac Insight home">
					<img src={logo} alt="Cardiac Insight" width="122" height="32" />
				</a>
				<ul class="contact-list">
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
							<path d="M3 5h18a1 1 0 0 1 1 1v.4l-10 6.600L2 6.400V6a1 1 0 0 1 1-1Zm19 3.800V18a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V8.800l10 6.600 10-6.600Z" />
						</svg>
						<a href="mailto:info@cardiacinsightinc.com">info@cardiacinsightinc.com</a>
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
							<path d="M6.600 10.800a15 15 0 0 0 6.600 6.600l2.200-2.200a1 1 0 0 1 1-.25c1.100.37 2.300.57 3.600.57a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.500a1 1 0 0 1 1 1c0 1.300.2 2.500.57 3.600a1 1 0 0 1-.25 1l-2.200 2.200Z" />
						</svg>
						<a href="tel:+12065962060">(206) 596-2060</a>
					</li>
					<li>
						<svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
							<path d="M6.600 10.800a15 15 0 0 0 6.600 6.600l2.200-2.200a1 1 0 0 1 1-.25c1.100.37 2.300.57 3.600.57a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.500a1 1 0 0 1 1 1c0 1.300.2 2.500.57 3.600a1 1 0 0 1-.25 1l-2.200 2.200Z" />
						</svg>
						<a href="tel:+14256293231">(425) 629-3231</a>
					</li>
					<li class="address">
						<svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
							<path d="M12 2a7 7 0 0 0-7 7c0 5.200 7 13 7 13s7-7.800 7-13a7 7 0 0 0-7-7Zm0 9.500A2.500 2.500 0 1 1 12 6.500a2.500 2.500 0 0 1 0 5Z" />
						</svg>
						<address>2375 130th Ave NE Ste #101 Bellevue, Washington, 98005</address>
					</li>
				</ul>
			</div>

			<nav class="link-groups" aria-label="Footer">
				{#each groups as group, i (i)}
					<div class="link-group">
						<h3 class="group-heading">{group.heading}</h3>
						<ul>
							{#each group.links as link (link.label)}
								<li><a href={link.href}>{link.label}</a></li>
							{/each}
						</ul>
					</div>
				{/each}
			</nav>
		</div>

		<div class="footer-bottom">
			<p class="copyright">© 2025 Cardiac Insight, Inc. All rights reserved.</p>
			<ul class="socials">
				{#each socials as s (s.label)}
					<li>
						<a href={s.href} aria-label={s.label} class="social">
							<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
								<path d={s.path} />
							</svg>
						</a>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</footer>

<style>
	.footer {
		background-color: #f3f6f4;
		color: #0b0f19;
		padding: clamp(3.5rem, 6vw, 5rem) 1.5rem 2.5rem;
	}

	.footer-inner {
		max-width: 1260px;
		margin: 0 auto;
	}

	.cta {
		display: grid;
		grid-template-columns: minmax(0, 1.1fr) minmax(0, 1fr);
		gap: clamp(2rem, 5vw, 4rem);
		align-items: center;
	}

	.cta-title {
		margin: 0;
		color: #02152b;
		font-size: clamp(2.2rem, 4.6vw, 3.9rem);
		font-weight: 700;
		line-height: 1.16;
		letter-spacing: -0.025em;
	}

	.cta-text {
		margin: 0;
		font-size: clamp(0.98rem, 1.2vw, 1.12rem);
		line-height: 1.8;
	}

	.cta-actions {
		margin-top: 1.75rem;
		display: flex;
		flex-wrap: wrap;
		gap: 0.75rem;
	}

	.btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.95rem 1.65rem;
		border-radius: 9999px;
		border: 1px solid #173e68;
		font-size: 1rem;
		text-decoration: none;
		transition:
			background-color 150ms ease,
			color 150ms ease;
	}

	.btn-primary {
		background-color: #173e68;
		color: #ffffff;
	}

	.btn-primary:hover {
		background-color: #0f2d4d;
	}

	.btn-outline {
		background-color: #ffffff;
		color: #0b0f19;
		border-color: #0b0f19;
	}

	.btn-outline:hover {
		background-color: #0b0f19;
		color: #ffffff;
	}

	.btn:focus-visible,
	.footer a:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 3px;
	}

	.footer-main {
		margin-top: clamp(3rem, 6vw, 5rem);
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr);
		gap: 3rem;
		padding-bottom: 3.5rem;
		border-bottom: 1px solid #e3e8e5;
	}

	.footer-logo {
		display: inline-block;
	}

	.contact-list {
		list-style: none;
		margin: 1.75rem 0 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 1.1rem;
	}

	.contact-list li {
		display: flex;
		align-items: center;
		gap: 0.8rem;
	}

	.contact-list li.address {
		align-items: flex-start;
	}

	.contact-list svg {
		flex-shrink: 0;
	}

	.contact-list a,
	.contact-list address {
		color: inherit;
		font-style: normal;
		font-size: 1.05rem;
		line-height: 1.35;
		text-decoration: none;
	}

	.contact-list address {
		max-width: 260px;
	}

	.contact-list a:hover,
	.link-group a:hover {
		text-decoration: underline;
	}

	.link-groups {
		display: grid;
		grid-template-columns: repeat(4, auto);
		justify-content: space-between;
		gap: 2rem;
	}

	.group-heading {
		margin: 0 0 1.9rem;
		color: #6b7a70;
		font-size: 1.05rem;
		font-weight: 400;
	}

	.link-group ul {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 1.45rem;
	}

	.link-group a {
		color: inherit;
		font-size: 1.05rem;
		text-decoration: none;
	}

	.footer-bottom {
		margin-top: 3rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
		flex-wrap: wrap;
	}

	.copyright {
		margin: 0;
		color: #6b7a70;
		font-size: 1.05rem;
	}

	.socials {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		gap: 0.75rem;
	}

	.social {
		width: 40px;
		height: 40px;
		border-radius: 8px;
		background-color: #061a33;
		color: #ffffff;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		transition: background-color 150ms ease;
	}

	.social:hover {
		background-color: #173e68;
	}

	@media (max-width: 960px) {
		.cta,
		.footer-main {
			grid-template-columns: 1fr;
		}
	}

	@media (max-width: 560px) {
		.link-groups {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}
	}
</style>
