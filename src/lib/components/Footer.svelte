<script>
	const contacts = [
		{ label: 'Email', value: 'alexander.kim.417@gmail.com', href: 'mailto:alexander.kim.417@gmail.com' },
		{ label: 'LinkedIn', value: 'linkedin.com/in/akim42003', href: 'https://www.linkedin.com/in/akim42003' },
		{ label: 'GitHub', value: 'github.com/akim42003', href: 'https://github.com/akim42003' }
	];
</script>

<footer class="footer">
	<div class="container">
		<div class="footer-content">
			<div class="contact-section">
				<h3>Contact</h3>
				<p>Feel free to connect or comment about any of my work.</p>
				<ul class="contact-list">
					{#each contacts as contact}
						<li>
							<span class="contact-label">{contact.label}:</span>
							<a href={contact.href} target={contact.href.startsWith('http') ? '_blank' : undefined} rel="noopener noreferrer">
								{contact.value}
							</a>
						</li>
					{/each}
				</ul>
			</div>
		</div>

		<div class="footer-bottom">
			<p>&copy; March 2026 Alex Kim. Built with SvelteKit.</p>
		</div>
	</div>
</footer>

<style>
	.footer {
		margin-top: 2rem;
		padding: 2.5rem 0 2rem;
	}

	.footer-content {
		margin-bottom: 2rem;
	}

	h3 {
		font-size: 1.4rem;
		margin-bottom: 0.5rem;
	}

	.contact-section > p {
		color: var(--color-text-muted);
		margin-bottom: 1rem;
	}

	.contact-list {
		list-style: none;
		display: grid;
		gap: 0.35rem;
	}

	.contact-label {
		color: var(--color-text-muted);
		margin-right: 0.25rem;
	}

	@media (max-width: 768px) {
		.footer {
			margin-top: 0;
			padding-top: 1.75rem;
		}
	}

	.footer-bottom p {
		color: var(--color-text-muted);
		font-size: 0.95rem;
		font-style: italic;
	}
</style>
