<script>
    import Navbar from "$lib/components/Navbar.svelte";
    import Hero from "$lib/components/Hero.svelte";
    import About from "$lib/components/About.svelte";
    import Publications from "$lib/components/Publications.svelte";
    import Footer from "$lib/components/Footer.svelte";
</script>

<svelte:head>
    <title>Alex Kim</title>
</svelte:head>

<div class="page">
    <Navbar />
    <main>
        <section id="home">
            <Hero />
        </section>
        <section id="about">
            <About />
        </section>
        <section id="publications">
            <Publications />
        </section>
    </main>
    <Footer />
</div>

<style>
    .page {
        min-height: 100vh;
    }

    main {
        padding-top: var(--header-h);
    }

    section {
        padding: 2.5rem 0;
        scroll-margin-top: calc(var(--header-h) - 2rem);
    }

    @media (max-width: 768px) {
        section {
            padding: 1.75rem 0;
        }
    }
</style>
