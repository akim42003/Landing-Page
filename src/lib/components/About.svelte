<script>
    import { base } from "$app/paths";
</script>

<div class="container about fade-in">
    <h2 class="section-title">About</h2>

    <div class="about-grid">
        <div class="about-content">
            <p>
		I earned my BA in Mathematics from <strong>Hamilton College</strong> in 2025. My favorite courses were Graph Theory and Modern Algebra. As an undergrad, I was a research intern at the <a href = "https://www.musculoskeletal.ai/">Musculoskeletal Informatics Group</a> at <strong>Boston Children's Hospital</strong> led by Dr. Ata Kiapour, and lead an independent research project for the music department as an <strong> Emerson Fellow</strong> in 2024. 
            </p>
	<p> After undergrad, I worked at <strong>Epic Systems</strong> and took courses at <strong>UW-Madison</strong> in the mathematics and computer-science departments where I enjoyed studying high dimensional statistics and measure theory.
	</p>
	<p>
                        In my freetime, I play volleyball,
                        surf, cook, and enjoy reading and writing for my <a href = "https://blog.alexmkim.io/">blog</a>.
                    </p>
        </div>

        <div class="about-image-container">
            <img src="{base}/selfie.jpeg" alt="Alex Kim" class="about-image" />
            <p class="image-caption">DGX Station at BCH MIG 2021</p>
        </div>
    </div>
</div>

<style>
    /* Same idea as the hero: the photo scales to the text column, its top
       on the first line's cap height and its caption on the last baseline */
    .about-grid {
        display: grid;
        grid-template-columns: 1fr 240px;
        gap: 2.5rem;
        align-items: stretch;
    }

    .about-content p {
        margin-bottom: 1.25rem;
        font-size: 1.05rem;
    }

    .about-content p:first-child {
        text-box: trim-start cap alphabetic;
    }

    .about-content p:last-child {
        margin-bottom: 0;
        text-box: trim-end cap alphabetic;
    }

    .about-image-container {
        display: flex;
        flex-direction: column;
    }

    /* Zero basis so the photo adds no height of its own; it fills
       whatever height the text sets */
    .about-image {
        display: block;
        flex: 1 1 0;
        min-height: 0;
        height: 0;
        width: 100%;
        object-fit: cover;
        border-radius: 8px;
    }

    .image-caption {
        font-size: 0.85rem;
        color: var(--color-text-muted);
        margin-top: 0.4rem;
        font-style: italic;
        text-box: trim-end cap alphabetic;
    }

    /* Medium widths: shrink to match the hero's round photo (220px) */
    @media (max-width: 1100px) {
        .about-grid {
            grid-template-columns: 1fr 200px;
            gap: 2rem;
        }
    }

    /* Phones: the photo drops out, text runs full width */
    @media (max-width: 768px) {
        .about-grid {
            grid-template-columns: 1fr;
        }

        .about-image-container {
            display: none;
        }

        .about-content p:first-child,
        .about-content p:last-child {
            text-box: normal;
        }
    }
</style>
