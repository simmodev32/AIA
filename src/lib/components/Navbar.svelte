<script>
  import { onMount } from 'svelte';

  let scrolled = $state(false);
  let mobileOpen = $state(false);

  onMount(() => {
    const handleScroll = () => {
      scrolled = window.scrollY > 60;
    };
    window.addEventListener('scroll', handleScroll, { passive: true });
    return () => window.removeEventListener('scroll', handleScroll);
  });
</script>

<nav class:scrolled>
  <div class="nav-logo">
    <img src="/images/aia-logo.png" alt="AIA Logo" />
  </div>

<ul class="nav-links" class:open={mobileOpen}>
    <li><a href="#about" onclick={() => mobileOpen = false}>About</a></li>
    <li><a href="#programs" onclick={() => mobileOpen = false}>Programs</a></li>
    <li><a href="#scholarships" onclick={() => mobileOpen = false}>Scholarships</a></li>
    <li><a href="#coach" onclick={() => mobileOpen = false}>Coaching Staff</a></li>
</ul>

<a href="#contact" class="nav-cta">Apply Now</a>


  <button class="nav-toggle" onclick={() => mobileOpen = !mobileOpen} aria-label="Menu">
    <span></span>
    <span></span>
    <span></span>
  </button>
</nav>

<style>
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 13vw;
    height: 80px;
    background: transparent;
    transition: background 0.35s ease, backdrop-filter 0.35s ease;
  }

  nav.scrolled {
    background: rgba(13, 27, 62, 0.92);
    backdrop-filter: blur(12px);
  }

  .nav-logo {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .nav-logo img {
    height: 52px;
    width: 52px;
    object-fit: contain;
  }

  .nav-brand {
    font-family: var(--font-display);
    font-size: 1rem;
    color: var(--white);
    line-height: 1.2;
    letter-spacing: 0.04em;
    text-transform: uppercase;
  }

  .nav-links {
    display: flex;
    align-items: center;
    gap: 2.5rem;
  }

  .nav-links a {
    font-family: var(--font-body);
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--white);
    opacity: 0.85;
    transition: opacity 0.2s;
  }

  .nav-links a:hover { opacity: 1; }

.nav-cta {
    background: var(--sky);
    color: var(--navy);
    font-family: var(--font-body);
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    padding: 10px 22px;
    border-radius: 4px;
    transition: background 0.2s;
}

.nav-cta:hover { background: var(--sky-light); }

@media (max-width: 768px) {
    .nav-cta { display: none; }
}


  .nav-toggle {
    display: none;
    flex-direction: column;
    gap: 5px;
    cursor: pointer;
    padding: 4px;
    background: none;
    border: none;
  }

  .nav-toggle span {
    width: 24px;
    height: 2px;
    background: var(--white);
    border-radius: 2px;
    display: block;
  }

  @media (max-width: 768px) {
    .nav-toggle { display: flex; }

    .nav-links {
      display: none;
      flex-direction: column;
      position: absolute;
      top: 80px;
      left: 0; right: 0;
      background: rgba(13, 27, 62, 0.97);
      padding: 1.5rem 5vw;
      gap: 1.2rem;
    }

    .nav-links.open { display: flex; }
  }
</style>