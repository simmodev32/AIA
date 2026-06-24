<script>
  import { onMount } from 'svelte';
</script>

<svelte:head>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link href="https://fonts.googleapis.com/css2?family=Momo+Trust+Display&family=DM+Sans:ital,opsz,wght@0,9..40,100..1000;1,9..40,100..1000&display=swap" rel="stylesheet" />
</svelte:head>

<slot />

<style>
  :global(*), :global(*::before), :global(*::after) {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  :global(:root) {
    --navy:          #0D1B3E;
    --navy-mid:      #122354;
    --sky:           #4AB3D9;
    --sky-light:     #7DCCE8;
    --white:         #FFFFFF;
    --off-white:     #F4F7FA;
    --slate:         #8FA3BF;
    --gold:          #E8A020;
    --font-display:  'Momo Trust Display', sans-serif;
    --font-body:     'DM Sans', sans-serif;
  }

  :global(html) {
    scroll-behavior: smooth;
  }

  :global(body) {
    font-family: var(--font-body);
    background: var(--white);
    color: var(--navy);
    overflow-x: hidden;
  }

  :global(img) {
    display: block;
    max-width: 100%;
  }

  :global(a) {
    text-decoration: none;
    color: inherit;
  }

  :global(ul) {
    list-style: none;
  }

  :global(.section-pad) {
    padding: 100px 0;
  }

  :global(.container) {
    max-width: 1280px;
    margin: 0 auto;
    padding: 0 5vw;
  }

  :global(.reveal) {
    opacity: 0;
    transform: translateY(28px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  :global(.reveal.visible) {
    opacity: 1;
    transform: translateY(0);
  }
</style>