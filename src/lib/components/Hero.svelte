<script>
    import { base } from "$app/paths";

    // The photo matches the sidebar's natural height so all three columns
    // share the same top and bottom lines. The sidebar is not stretched by
    // the row (align-self: flex-start), so its height never depends on the
    // photo's size and resizing can't feed back into a growing photo.
    let sidebarHeight = 0;
</script>

<div class="container hero fade-in">
    <div class="hero-columns">
        <div class="hero-left">
            <img
                src="{base}/lebron.jpg"
                alt="Alex Kim"
                class="headshot"
                style="--photo-size: {sidebarHeight ? sidebarHeight + 'px' : '240px'};"
            />
        </div>

        <div class="hero-right">
            <h1>Alexander Kim</h1>

            <p class="bio">
                I'm an Electrical and Computer Engineering PhD Student in the <a href="https://www.kamaleswaran.com/">Kamaleswaran Lab</a>
                at <strong>Duke University</strong>.
            </p>
            <p class="bio">
                As a graduate student, I research (geometric) representation learning, interpretability, and computer vision. My work strives to bring advances in machine-learning to clinical decision-making with in ways that perform well and are trustworthy. 
            </p>
        </div>

        <div class="hero-links" bind:clientHeight={sidebarHeight}>
            <div class="links-section">
                <h2>Links</h2>
                <div class="link-list">
                <a href="https://github.com/akim42003">Github</a>
                <a href="https://www.linkedin.com/in/akim42003">LinkedIn</a>
                <a href="https://scholar.google.com/citations?hl=en&user=_fNDBFgAAAAJ">Google Scholar</a>
                <a href="{base}/cv.pdf" target="_blank" rel="noopener noreferrer">Academic CV</a>
                </div>
            </div>

            <div class="edu-section">
                <h2>Education</h2>
                <div class="edu-list">
                <div class="edu-item">
                    <img src="{base}/icons/duke.png" alt="Duke University" class="edu-logo" />
                    <div class="edu-text">
                        <span class="edu-degree">ECE PhD Student</span>
                        <span class="edu-school">Duke University (2026-2031)</span>
                    </div>
                </div>
                <div class="edu-item">
                    <img src="{base}/icons/hamilton.png" alt="Hamilton College" class="edu-logo" />
                    <div class="edu-text">
                        <span class="edu-degree">BA - Mathematics (Music minor)</span>
                        <span class="edu-school">Hamilton College (2021-2025)</span>
                    </div>
                </div>
                </div>
            </div>
        </div>
    </div>
</div>

<style>
    .hero {
        padding-top: 1rem;
    }

    /* Photo, bio and sidebar all rest on one shared bottom line */
    .hero-columns {
        display: flex;
        gap: 3rem;
        align-items: stretch;
    }

    .hero-left {
        flex: 0 0 auto;
    }

    /* Name pinned to the top line, bio resting on the bottom line */
    .hero-right {
        flex: 1;
        min-width: 0;
        display: flex;
        flex-direction: column;
    }

    .hero-right .bio:first-of-type {
        margin-top: auto;
    }

    .hero-links {
        flex: 0 0 17.5rem;
        align-self: flex-start;
        display: flex;
        flex-direction: column;
        gap: 1.75rem;
    }

    h2 {
        font-size: 1.1rem;
        margin-bottom: 0.6rem;
    }

    .link-list {
        display: flex;
        flex-direction: column;
        align-items: flex-start;
        gap: 0.35rem;
        line-height: 1.4;
    }

    .headshot {
        display: block;
        width: min(var(--photo-size), 300px);
        height: min(var(--photo-size), 300px);
        border-radius: 50%;
        object-fit: cover;
    }

    .edu-list {
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .edu-item {
        display: flex;
        align-items: center;
        gap: 0.75rem;
    }

    .edu-logo {
        width: 40px;
        height: 28px;
        object-fit: contain;
        flex-shrink: 0;
    }

    .edu-text {
        display: flex;
        flex-direction: column;
        line-height: 1.35;
    }

    .edu-school {
        font-size: 0.9rem;
        color: var(--color-text-muted);
    }

    .hero-right h1 {
        font-size: clamp(2.2rem, 3.2vw, 3rem);
        margin-bottom: 1rem;
    }

    .bio {
        font-size: 1.1rem;
        margin-bottom: 1.25rem;
    }

    .bio:last-child {
        margin-bottom: 0;
    }

    /* Drop the space under the last line so its baseline sits on the
       photo's bottom edge (progressive: Chrome/Safari support text-box) */
    .bio:last-child,
    .edu-item:last-child .edu-school {
        text-box: trim-end cap alphabetic;
    }

    /* Likewise drop the space above the first line so cap tops meet
       the photo's top edge */
    .hero-right h1,
    .links-section h2 {
        text-box: trim-start cap alphabetic;
    }

    @media (max-width: 1100px) {
        .hero-columns {
            flex-wrap: wrap;
            gap: 2rem;
        }

        .headshot {
            width: 220px;
            height: 220px;
        }

        .hero-right .bio:first-of-type {
            margin-top: 0;
        }

        /* Alignment trims only matter side by side; use natural spacing */
        .bio:last-child,
        .edu-item:last-child .edu-school,
        .hero-right h1,
        .links-section h2 {
            text-box: normal;
        }

        .hero-links {
            flex: 1 0 100%;
            flex-direction: row;
            gap: 3rem;
            padding-top: 0;
        }
    }

    @media (max-width: 600px) {
        .hero-left {
            display: flex;
            justify-content: center;
            width: 100%;
        }

        .hero-links {
            flex-direction: column;
            gap: 1.75rem;
        }
    }
</style>
