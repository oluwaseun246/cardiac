<script lang="ts">
	import logo from '#lib/assets/logo.svg';

	interface NavChild {
		label: string;
		href: string;
	}

	interface NavItem {
		label: string;
		href?: string;
		children?: NavChild[];
	}

	interface Props {
		items?: NavItem[];
		ctaLabel?: string;
		ctaHref?: string;
		onCtaClick?: (event: MouseEvent) => void;
	}

	const defaultItems: NavItem[] = [
		{
			label: 'Company',
			children: [
				{ label: 'About Us', href: '#about' },
				{ label: 'Leadership', href: '#leadership' },
				{ label: 'Contact', href: '#contact' }
			]
		},
		{
			label: 'Cardea Solo',
			children: [
				{ label: 'Overview', href: '#cardea-solo' },
				{ label: 'How It Works', href: '#how-it-works' },
				{ label: 'Specifications', href: '#cardea-solo-specs' }
			]
		},
		{
			label: 'Cardea 2020',
			children: [
				{ label: 'Overview', href: '#cardea-2020' },
				{ label: 'Clinical Evidence', href: '#clinical-evidence' },
				{ label: 'School Screening', href: '#screening' }
			]
		},
		{
			label: 'Insight',
			children: [
				{ label: 'Resources', href: '#resources' },
				{ label: 'Case Studies', href: '#case-studies' }
			]
		},
		{
			label: 'News Room',
			children: [
				{ label: 'Press Releases', href: '#press' },
				{ label: 'Media Coverage', href: '#media' }
			]
		}
	];

	let {
		items = defaultItems,
		ctaLabel = 'Start Screening',
		ctaHref = '#screening',
		onCtaClick
	}: Props = $props();

	let openDropdown = $state<string | null>(null);
	let mobileMenuOpen = $state(false);
	let mobileExpanded = $state<string | null>(null);
	let headerEl: HTMLElement | undefined = $state();

	function toggleDropdown(label: string) {
		openDropdown = openDropdown === label ? null : label;
	}

	function closeAll() {
		openDropdown = null;
		mobileMenuOpen = false;
	}

	function handleWindowClick(event: MouseEvent) {
		if (headerEl && !headerEl.contains(event.target as Node)) {
			openDropdown = null;
		}
	}

	function handleKeydown(event: KeyboardEvent) {
		if (event.key === 'Escape') {
			closeAll();
		}
	}
</script>

<svelte:window onclick={handleWindowClick} onkeydown={handleKeydown} />

<header class="navbar" bind:this={headerEl}>
	<div class="navbar-inner">
		<a href="/" class="navbar-logo" aria-label="Cardiac Insight home" onclick={closeAll}>
			<img src={logo} alt="Cardiac Insight" width="122" height="32" />
		</a>

		<nav class="navbar-nav" aria-label="Primary navigation">
			{#each items as item (item.label)}
				{#if item.children?.length}
					<div class="nav-item">
						<button
							type="button"
							class={['nav-trigger', { 'is-open': openDropdown === item.label }]}
							aria-expanded={openDropdown === item.label}
							aria-haspopup="menu"
							onclick={() => toggleDropdown(item.label)}
						>
							<span>{item.label}</span>
							<svg
								class="chevron"
								width="14"
								height="14"
								viewBox="0 0 16 16"
								fill="none"
								aria-hidden="true"
							>
								<path
									d="M4 6L8 10L12 6"
									stroke="currentColor"
									stroke-width="1.6"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</button>

						{#if openDropdown === item.label}
							<div class="dropdown-menu" role="menu">
								{#each item.children as child (child.label)}
									<a
										href={child.href}
										class="dropdown-link"
										role="menuitem"
										onclick={() => (openDropdown = null)}
									>
										{child.label}
									</a>
								{/each}
							</div>
						{/if}
					</div>
				{:else}
					<a href={item.href ?? '#'} class="nav-trigger">
						<span>{item.label}</span>
					</a>
				{/if}
			{/each}
		</nav>

		<div class="navbar-actions">
			<a href={ctaHref} class="navbar-cta" onclick={onCtaClick}>
				{ctaLabel}
			</a>

			<button
				type="button"
				class="mobile-toggle"
				aria-label={mobileMenuOpen ? 'Close menu' : 'Open menu'}
				aria-expanded={mobileMenuOpen}
				onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
			>
				{#if mobileMenuOpen}
					<svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true">
						<path
							d="M6 6L18 18M18 6L6 18"
							stroke="currentColor"
							stroke-width="1.8"
							stroke-linecap="round"
						/>
					</svg>
				{:else}
					<svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true">
						<path
							d="M4 7H20M4 12H20M4 17H20"
							stroke="currentColor"
							stroke-width="1.8"
							stroke-linecap="round"
						/>
					</svg>
				{/if}
			</button>
		</div>
	</div>

	{#if mobileMenuOpen}
		<nav class="mobile-menu" aria-label="Mobile navigation">
			{#each items as item (item.label)}
				{#if item.children?.length}
					<div class="mobile-group">
						<button
							type="button"
							class={['mobile-trigger', { 'is-open': mobileExpanded === item.label }]}
							aria-expanded={mobileExpanded === item.label}
							onclick={() =>
								(mobileExpanded = mobileExpanded === item.label ? null : item.label)}
						>
							<span>{item.label}</span>
							<svg
								class="chevron"
								width="15"
								height="15"
								viewBox="0 0 16 16"
								fill="none"
								aria-hidden="true"
							>
								<path
									d="M4 6L8 10L12 6"
									stroke="currentColor"
									stroke-width="1.6"
									stroke-linecap="round"
									stroke-linejoin="round"
								/>
							</svg>
						</button>
						{#if mobileExpanded === item.label}
							<div class="mobile-submenu">
								{#each item.children as child (child.label)}
									<a href={child.href} class="mobile-sublink" onclick={closeAll}>
										{child.label}
									</a>
								{/each}
							</div>
						{/if}
					</div>
				{:else}
					<a href={item.href ?? '#'} class="mobile-trigger" onclick={closeAll}>
						{item.label}
					</a>
				{/if}
			{/each}

			<a
				href={ctaHref}
				class="mobile-cta"
				onclick={(e) => {
					closeAll();
					onCtaClick?.(e);
				}}
			>
				{ctaLabel}
			</a>
		</nav>
	{/if}
</header>

<style>
	.navbar {
		position: sticky;
		top: 0;
		z-index: 50;
		width: 100%;
		background-color: rgba(255, 255, 255, 0.96);
		backdrop-filter: blur(8px);
		border-bottom: 1px solid #eef1f5;
	}

	.navbar-inner {
		max-width: 1260px;
		height: 77px;
		margin: 0 auto;
		padding: 0 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 2rem;
	}

	.navbar-logo {
		display: inline-flex;
		align-items: center;
		flex-shrink: 0;
		text-decoration: none;
	}

	.navbar-logo:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 4px;
		border-radius: 6px;
	}

	.navbar-nav {
		display: flex;
		align-items: center;
		gap: clamp(1.25rem, 2.5vw, 2.5rem);
	}

	.nav-item {
		position: relative;
	}

	.nav-trigger {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		padding: 0.5rem 0.2rem;
		border: none;
		background: transparent;
		color: #14191f;
		font-size: 0.9375rem;
		font-weight: 500;
		line-height: 1.2;
		text-decoration: none;
		white-space: nowrap;
		cursor: pointer;
		transition: color 150ms ease;
	}

	.nav-trigger:hover,
	.nav-trigger.is-open {
		color: #173e68;
	}

	.nav-trigger:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 4px;
		border-radius: 6px;
	}

	.chevron {
		transition: transform 180ms ease;
	}

	.is-open .chevron {
		transform: rotate(180deg);
	}

	.dropdown-menu {
		position: absolute;
		top: calc(100% + 0.65rem);
		left: 50%;
		transform: translateX(-50%);
		min-width: 190px;
		padding: 0.45rem;
		background-color: #ffffff;
		border: 1px solid #eaeaea;
		border-radius: 12px;
		box-shadow: 0 12px 32px rgba(15, 22, 46, 0.08);
		display: flex;
		flex-direction: column;
		gap: 0.1rem;
	}

	.dropdown-link {
		padding: 0.6rem 0.85rem;
		border-radius: 8px;
		color: #14191f;
		font-size: 0.875rem;
		font-weight: 500;
		text-decoration: none;
		white-space: nowrap;
		transition:
			background-color 140ms ease,
			color 140ms ease;
	}

	.dropdown-link:hover {
		background-color: #f3f6fa;
		color: #173e68;
	}

	.navbar-actions {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		flex-shrink: 0;
	}

	.navbar-cta {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0.9rem 1.85rem;
		border-radius: 9999px;
		background-color: #173e68;
		color: #ffffff;
		font-size: 0.9375rem;
		font-weight: 500;
		line-height: 1;
		text-decoration: none;
		white-space: nowrap;
		transition:
			background-color 180ms ease,
			transform 180ms ease,
			box-shadow 180ms ease;
	}

	.navbar-cta:hover {
		background-color: #113052;
		transform: translateY(-1px);
		box-shadow: 0 8px 18px rgba(23, 62, 104, 0.18);
	}

	.navbar-cta:focus-visible {
		outline: 2px solid #173e68;
		outline-offset: 3px;
	}

	.mobile-toggle {
		display: none;
		align-items: center;
		justify-content: center;
		width: 40px;
		height: 40px;
		padding: 0;
		border: 1px solid #e5e9f0;
		border-radius: 10px;
		background-color: #ffffff;
		color: #14191f;
		cursor: pointer;
	}

	.mobile-menu {
		display: none;
	}

	@media (max-width: 960px) {
		.navbar-nav,
		.navbar-cta {
			display: none;
		}

		.mobile-toggle {
			display: inline-flex;
		}

		.mobile-menu {
			display: flex;
			flex-direction: column;
			gap: 0.25rem;
			padding: 0.75rem 1.5rem 1.5rem;
			background-color: #ffffff;
			border-top: 1px solid #eef1f5;
		}

		.mobile-group {
			border-bottom: 1px solid #f2f4f8;
		}

		.mobile-trigger {
			width: 100%;
			display: flex;
			align-items: center;
			justify-content: space-between;
			padding: 0.85rem 0.25rem;
			border: none;
			background: transparent;
			color: #14191f;
			font-size: 1rem;
			font-weight: 500;
			text-decoration: none;
			cursor: pointer;
		}

		.mobile-submenu {
			display: flex;
			flex-direction: column;
			padding: 0 0 0.75rem 0.85rem;
			gap: 0.15rem;
		}

		.mobile-sublink {
			padding: 0.5rem 0.25rem;
			color: #4f5765;
			font-size: 0.9375rem;
			text-decoration: none;
		}

		.mobile-cta {
			margin-top: 1rem;
			display: inline-flex;
			align-items: center;
			justify-content: center;
			padding: 0.95rem 1.5rem;
			border-radius: 9999px;
			background-color: #173e68;
			color: #ffffff;
			font-size: 0.9375rem;
			font-weight: 500;
			text-decoration: none;
		}
	}
</style>
