<script>
    import { base } from "$app/paths";

    let menuOpen = false;

    function toggleMenu() {
        menuOpen = !menuOpen;
    }

    function closeMenu() {
        menuOpen = false;
    }
</script>

<nav class="navbar">
    <div class="container nav-container">
        <a href="{base}/" class="logo">Alexander Kim</a>

        <button
            class="menu-toggle"
            on:click={toggleMenu}
            aria-label="Toggle menu"
        >
            {#if menuOpen}
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                >
                    <line x1="18" y1="6" x2="6" y2="18"></line>
                    <line x1="6" y1="6" x2="18" y2="18"></line>
                </svg>
            {:else}
                <svg
                    xmlns="http://www.w3.org/2000/svg"
                    width="24"
                    height="24"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                >
                    <line x1="3" y1="12" x2="21" y2="12"></line>
                    <line x1="3" y1="6" x2="21" y2="6"></line>
                    <line x1="3" y1="18" x2="21" y2="18"></line>
                </svg>
            {/if}
        </button>

        <ul class="nav-links" class:open={menuOpen}>
            <li><a href="#home" on:click={closeMenu}>Home</a></li>
            <li><a href="#about" on:click={closeMenu}>About</a></li>
            <li>
                <a href="#publications" on:click={closeMenu}>Publications</a>
            </li>
            <li>
                <a
                    href="https://blog.alexmkim.io"
                    target="_blank"
                    rel="noopener noreferrer">Blog</a
                >
            </li>
        </ul>
    </div>
</nav>

<style>
    .navbar {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        background: var(--color-bg);
        z-index: 100;
    }

    .nav-container {
        display: flex;
        justify-content: space-between;
        align-items: center;
        height: var(--header-h);
    }

    .navbar a {
        background-image: none;
        font-style: italic;
    }

    .logo {
        font-size: 1.1rem;
    }

    .menu-toggle {
        display: none;
        background: none;
        border: none;
        cursor: pointer;
        color: var(--color-text);
        padding: 0.5rem;
    }

    .nav-links {
        display: flex;
        list-style: none;
        gap: 1.25rem;
    }

    .nav-links a:hover,
    .logo:hover {
        color: var(--color-text-muted);
    }

    @media (max-width: 640px) {
        .menu-toggle {
            display: block;
        }

        .nav-links {
            position: absolute;
            top: var(--header-h);
            left: 0;
            right: 0;
            flex-direction: column;
            background: var(--color-bg);
            border-bottom: 1px solid var(--color-rule);
            padding: 0.5rem 1.25rem 1.25rem;
            gap: 0.75rem;
            display: none;
        }

        .nav-links.open {
            display: flex;
        }
    }
</style>
