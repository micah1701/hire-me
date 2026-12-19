<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import RetroButton from "./RetroButton.svelte";

  let menuOpen = false;
  let scrolled = false;
  let scrollTicking = false;

  function toggleMenu() {
    menuOpen = !menuOpen;
  }

  function handleScroll() {
    if (scrollTicking) return;
    scrollTicking = true;
    requestAnimationFrame(() => {
      scrolled = window.scrollY > 24;
      scrollTicking = false;
    });
  }

  onMount(() => {
    window.addEventListener("scroll", handleScroll, { passive: true });
    handleScroll();
  });

  onDestroy(() => {
    if (typeof window !== "undefined") {
      window.removeEventListener("scroll", handleScroll);
    }
  });

  function scrollToSection(e: Event, id: string) {
    e.preventDefault();
    menuOpen = false;
    const element = document.getElementById(id);
    if (element) {
      const header = document.querySelector(".site-header") as HTMLElement;
      const headerHeight = header ? header.offsetHeight : 0;
      const elementPosition =
        element.getBoundingClientRect().top + window.pageYOffset;
      window.scrollTo({
        top: elementPosition - headerHeight - 20,
        behavior: "smooth",
      });
    }
  }
</script>

<header class="site-header" class:is-scrolled={scrolled}>
  <div class="nav-container">
    <a href="#top" class="brand" on:click={(e) => scrollToSection(e, "top")}>
      <img src="/logo.png" alt="Creative Ad-Hoc Solutions" class="brand-logo" />
      <span class="brand-wordmark font-mono">
        Micah Murray<br />is Creative Ad-Hoc Solutions
      </span>
    </a>

    <div
      class="menu-toggle font-pixel"
      on:click={toggleMenu}
      on:keydown={(e) => (e.key === "Enter" || e.key === " ") && toggleMenu()}
      role="button"
      tabindex="0"
      aria-label="Toggle menu"
    >
      ☰
    </div>

    <nav class="nav-links font-mono" class:active={menuOpen}>
      <a href="#projects" on:click={(e) => scrollToSection(e, "projects")}>
        Projects
      </a>
      <a href="#about" on:click={(e) => scrollToSection(e, "about")}>About</a>
      <a href="#hire" on:click={(e) => scrollToSection(e, "hire")}>Hire</a>
      <a
        href="#plain-english"
        on:click={(e) => scrollToSection(e, "plain-english")}
      >
        Plain-English
      </a>
      <!-- <a href="#skills" on:click={(e) => scrollToSection(e, "skills")}>Stack</a> -->
      <RetroButton href="#resume" variant="primary">Résumé</RetroButton>
    </nav>
  </div>
</header>

<style>
  .site-header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: var(--arcade-bg);
    border-bottom: 4px solid var(--arcade-border);
  }

  /* Solid header, but a translucent gradient tail hints that content is
     scrolling underneath it rather than just stopping dead at the edge. */
  .site-header::after {
    content: "";
    position: absolute;
    left: 0;
    right: 0;
    top: 100%;
    height: 28px;
    background: linear-gradient(to bottom, rgba(8, 10, 20, 0.45), transparent);
    pointer-events: none;
  }

  .nav-container {
    max-width: 1180px;
    margin: 0 auto;
    padding: 14px 24px;
    display: flex;
    align-items: center;
    gap: 24px;
    flex-wrap: wrap;
    transition: padding 0.25s ease;
  }

  .site-header.is-scrolled .nav-container {
    padding-top: 8px;
    padding-bottom: 8px;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;
  }

  .brand-logo {
    height: 100px;
    width: auto;
    display: block;
    transition: height 0.25s ease;
  }

  .site-header.is-scrolled .brand-logo {
    height: 52px;
  }

  .brand-wordmark {
    font-size: 14px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--arcade-muted);
    line-height: 1.5;
    display: block;
  }

  .menu-toggle {
    display: none;
    flex-shrink: 0;
    margin-left: auto;
    font-size: 22px;
    cursor: pointer;
    color: var(--arcade-text);
  }

  .nav-links {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 22px;
    flex-wrap: wrap;
    font-size: 13px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .nav-links a:not(.btn-pixel) {
    color: #cfd8f0;
  }
  .nav-links a:not(.btn-pixel):hover {
    color: var(--arcade-teal);
  }

  /* The header sits above the scanline overlay (z-index 60/61) so it stays
     crisp, but that leaves the Résumé button reading brighter/more saturated
     than everything else the overlay still dims. Tone it down to match. */
  .nav-links :global(.btn-pixel) {
    filter: saturate(0.7) brightness(0.7);
    transition:
      background 0.15s ease,
      box-shadow 0.25s ease,
      transform 0.1s ease,
      padding 0.25s ease;
  }

  .site-header.is-scrolled .nav-links :global(.btn-pixel) {
    padding: 10px 16px;
    box-shadow: 4px 4px 0 #17204a;
  }

  @media (max-width: 480px) {
    .brand-wordmark {
      display: none;
    }
  }

  @media (max-width: 720px) {
    .menu-toggle {
      display: block;
    }
    .nav-links {
      display: none;
      width: 100%;
      margin-left: 0;
      flex-direction: column;
      align-items: flex-start;
      gap: 16px;
      padding-top: 12px;
    }
    .nav-links.active {
      display: flex;
    }
  }
</style>
