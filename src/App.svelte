<script lang="ts">
  import Header from './lib/Header.svelte';
  import Hero from './lib/Hero.svelte';
  import Hire from './lib/Hire.svelte';
  import VideoSeries from './lib/VideoSeries.svelte';
  import Work from './lib/Work.svelte';
  // import Skills from './lib/Skills.svelte'; // "The Stack" section, hidden for now
  import About from './lib/About.svelte';
  import Resume from './lib/Resume.svelte';
  import Contact from './lib/Contact.svelte';
  import Footer from './lib/Footer.svelte';
  import ProjectModal from './lib/ProjectModal.svelte';
  import ScanlineOverlay from './lib/ScanlineOverlay.svelte';
  import ScrollBuddy from './lib/ScrollBuddy.svelte';
  import KonamiEasterEgg from './lib/KonamiEasterEgg.svelte';

  let activeModal: string | null = null;

  function openModal(projectId: string) {
    activeModal = projectId;
  }

  function closeModal() {
    activeModal = null;
  }
</script>

<ScanlineOverlay />

<Header />
<Hero />
<Work on:openModal={(e) => openModal(e.detail)} />
<About />
<Hire />
<Resume />
<VideoSeries />
<!-- "The Stack" section, hidden for now to shorten the page. Uncomment (and the import above) to bring it back. -->
<!-- <Skills /> -->
<Contact />
<Footer />

{#if activeModal}
  <ProjectModal projectId={activeModal} on:close={closeModal} />
{/if}

<ScrollBuddy />
<KonamiEasterEgg />
