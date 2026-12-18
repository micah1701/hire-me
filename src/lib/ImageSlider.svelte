<script lang="ts" context="module">
  // A slide is an image path, or a YouTube video. An empty video ID shows a
  // "coming soon" panel so a slot can be reserved before the video exists.
  export type Slide = string | { youtube: string };
</script>

<script lang="ts">
  export let images: Slide[];
  export let alt: string;

  let currentIndex = 0;

  function showSlide(index: number) {
    currentIndex = (index + images.length) % images.length;
  }

  function prev() {
    showSlide(currentIndex - 1);
  }

  function next() {
    showSlide(currentIndex + 1);
  }
</script>

<div class="slider">
  <div class="slides">
    {#each images as slide, i}
      {#if typeof slide === "string"}
        <img src={slide} alt="{alt} screenshot {i + 1}" class:active={i === currentIndex} />
      {:else if i === currentIndex}
        <!-- Only mounted while active, so leaving the slide stops playback -->
        <div class="video-frame">
          {#if slide.youtube}
            <iframe
              src="https://www.youtube-nocookie.com/embed/{slide.youtube}"
              title="{alt} demo video"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              referrerpolicy="strict-origin-when-cross-origin"
              allowfullscreen
            ></iframe>
          {:else}
            <p class="video-placeholder font-pixel">Demo video coming soon</p>
          {/if}
        </div>
      {/if}
    {/each}
  </div>
  {#if images.length > 1}
    <button class="slider-nav prev font-pixel" on:click={prev} aria-label="Previous slide">&#10094;</button>
    <button class="slider-nav next font-pixel" on:click={next} aria-label="Next slide">&#10095;</button>
  {/if}
</div>

<style>
  .slider {
    position: relative;
    max-width: 100%;
    margin: 1rem 0 2rem;
    overflow: hidden;
    border: 4px solid var(--arcade-border);
  }
  .slides img {
    width: 100%;
    display: none;
  }
  .slides img.active {
    display: block;
  }

  .video-frame {
    position: relative;
    aspect-ratio: 16 / 9;
    background: #0d1024;
  }
  .video-frame iframe {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
  }
  .video-placeholder {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0;
    font-size: 12px;
    color: var(--arcade-muted);
  }

  .slider-nav {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(8, 10, 20, 0.7);
    color: var(--arcade-teal);
    border: 2px solid var(--arcade-border);
    padding: 0.5rem 0.8rem;
    cursor: pointer;
    font-size: 0.9rem;
  }
  .slider-nav:hover {
    background: var(--arcade-teal);
    color: #05060f;
  }
  .prev {
    left: 10px;
  }
  .next {
    right: 10px;
  }
</style>
