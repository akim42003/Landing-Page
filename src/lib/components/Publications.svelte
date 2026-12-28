<script>
	const publications = [
		{
			id: 1,
			title: 'Large Language Models for Zero-Shot Procedure Extraction in Orthopedic Surgery: A Comparative Evaluation',
			venue: 'Scientific Reports',
			year: '2025',
			link: 'https://www.nature.com/articles/s41598-026-52928-3'
		},
		{
			id: 2,
			title: 'Machine Learning Approaches to Vocal Register Classification in Contemporary Male Pop Music',
		venue: 'arXiv',
			year: '2025',
			link: 'https://arxiv.org/abs/2505.11378'
		},
		{
			id: 3,
			title: 'Intermediate Domain Finetuning for Weakly Supervised Domain-adaptive Clinical NER',
			venue: 'ACL Anthology Bio NLP',
			year: '2023',
			link: 'https://aclanthology.org/2023.bionlp-1.29/'
		},
		{
			id: 4,
			title: 'Prevalence and Predictors of Concomitant Meniscal and Ligamentous Injuries Associated With ACL Surgery: An Analysis of 20 Years of ACL Reconstruction at a Tertiary Care Children\'s Hospital',
			venue: 'The American Journal of Sports Medicine',
			year: '2023',
			link: 'https://journals.sagepub.com/doi/full/10.1177/03635465231205556'
		},
		{
			id: 5,
			title: 'Distracted Driving Laws and Motor Vehicle Crash Fatalities',
			venue: 'Pediatrics',
			year: '2020',
			link: 'https://publications.aap.org/pediatrics/article-abstract/145/6/e20193621/76936/Distracted-Driving-Laws-and-Motor-Vehicle-Crash?redirectedFrom=fulltext'
		}
	];

	let showAll = false;
	$: displayedPublications = showAll ? publications : publications.slice(0, 3);
</script>

<div class="container publications fade-in">
	<h2 class="section-title">Academic Papers</h2>
	<p class="publications-intro">
		Publications and pre-prints in reverse chronological order.
	</p>

	<div class="publications-list">
		{#each displayedPublications as pub}
			<article class="publication-card">
				<h3>
					<a href={pub.link} target="_blank" rel="noopener noreferrer">
						{pub.title}
					</a>
				</h3>
				<div class="publication-meta">
					<em>{pub.venue}</em>, {pub.year}
				</div>
			</article>
		{/each}
	</div>

	{#if publications.length > 3}
		<button class="text-btn" on:click={() => showAll = !showAll}>
			{showAll ? 'Show fewer publications' : 'Show all publications'}
		</button>
	{/if}
</div>

<style>
	.publications-intro {
		color: var(--color-text-muted);
		margin: -0.75rem 0 1.75rem;
	}

	.publications-list {
		display: grid;
		gap: 1.25rem;
		margin-bottom: 1.5rem;
	}

	.publication-card h3 {
		font-size: 1.1rem;
		font-weight: 400;
		line-height: 1.4;
		margin-bottom: 0.3rem;
	}

	.publication-card h3 a {
		background-image: none;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 0.18em;
	}

	.publication-meta {
		font-size: 0.9rem;
		color: var(--color-text-muted);
	}
</style>
