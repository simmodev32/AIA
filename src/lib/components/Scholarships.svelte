<script>
  import { onMount } from 'svelte';

  const scholars = [
    {
      name: 'Michon Amos',
      school: 'Talladega College',
      year: '2024',
      quote: 'AIA gave me the tools, the exposure, and the belief. Two years later I had a full ride to Penn State.',
      initials: 'MA',
      image: '/images/scholar1.png'
    },
    {
      name: 'De Jon Lezama',
      school: 'Adirondack Community College',
      year: '2026',
      quote: 'The recruitment process felt impossible until AIA stepped in. They opened doors I didn\'t even know existed.',
      initials: 'DJL',
      image: '/images/scholar2.png'
    },
    {
      name: 'Desailly Bastien-Cowan',
      school: 'Northeast Texas Community College',
      year: '2024',
      quote: 'From training in Trinidad to playing D1 in California. AIA made that real.',
      initials: 'DBC',
      image: '/images/scholar3.png'
    },
    {
      name: 'Elizabeth ‘Lizzy’ DeGannes',
      school: 'Brooklyn College',
      year: '2024',
      quote: 'As a female athlete the pathway wasn\'t always clear. AIA\'s women\'s program changed everything for me.',
      initials: 'ED',
      image: '/images/scholar4.png'
    }
  ];

  const sch_stats = [
    { n: '10+', l: 'Scholarships Secured' },
    { n: '$500k+', l: 'Total Aid Value' },
    { n: '4', l: 'Countries Placed' },
    { n: '65%', l: 'Division I Placements' }
  ];

  let current = $state(0);
  let interval;

  onMount(() => {
    interval = setInterval(() => {
      current = (current + 1) % scholars.length;
    }, 5000);

    return () => clearInterval(interval);
  });

  function goTo(index) {
    current = index;
    clearInterval(interval);
    interval = setInterval(() => {
      current = (current + 1) % scholars.length;
    }, 5000);
  }
</script>

<section class="scholarships section-pad" id="scholarships">
  <div class="container">

    <!-- TOP: Info -->
    <div class="sch-header reveal">
      <div class="sch-header-left">
        <div class="section-label">Scholarship Placement</div>
        <h2 class="section-title">We Open Doors.</h2>
        <p class="section-body">
          AIA has a proven track record of placing student-athletes at top US universities with significant financial aid. We handle the recruitment process from start to finish.
        </p>
      </div>
      <div class="sch-stats">
        {#each sch_stats as stat}
          <div class="sch-stat">
            <span class="n">{stat.n}</span>
            <span class="l">{stat.l}</span>
          </div>
        {/each}
      </div>
    </div>

    <!-- SLIDER -->
    <div class="slider">
      <div class="slider-track" style="transform: translateX(-{current * 100}%)">
        {#each scholars as scholar}
          <div class="slide">
            <!-- LEFT: Image -->
            <div class="slide-image">
              <img src={scholar.image} alt={scholar.name}/>
              <div class="slide-avatar">{scholar.initials}</div>
            </div>

            <!-- RIGHT: Info -->
            <div class="slide-info">
              <div class="slide-school">
                <svg viewBox="0 0 14 14" fill="none" width="14" height="14">
                  <path d="M7 1L9 5H13L10 7.5L11 12L7 9.5L3 12L4 7.5L1 5H5L7 1Z" stroke="#4AB3D9" stroke-width="1.2" stroke-linejoin="round"/>
                </svg>
                {scholar.school} · {scholar.year}
              </div>
              <h3 class="slide-name">{scholar.name}</h3>
              <p class="slide-quote">"{scholar.quote}"</p>
            </div>
          </div>
        {/each}
      </div>

      <!-- Dots -->
      <div class="slider-dots">
        {#each scholars as _, i}
          <button
            class="dot"
            class:active={i === current}
            onclick={() => goTo(i)}
            aria-label="Go to slide {i + 1}"
          ></button>
        {/each}
      </div>
    </div>

  </div>
</section>

<style>
  .scholarships {
    background: #F4F7FA;
  }

  .sch-header {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6vw;
    align-items: center;
    margin-bottom: 4rem;
  }

  .section-label {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: #4AB3D9;
    margin-bottom: 1rem;
  }

  .section-label::before {
    content: '';
    width: 24px;
    height: 2px;
    background: #4AB3D9;
  }

  .section-title {
    font-family: var(--font-display);
    font-size: clamp(2rem, 4vw, 3.2rem);
    color: #0D1B3E;
    line-height: 1.0;
    text-transform: uppercase;
    letter-spacing: -0.01em;
    margin-bottom: 1rem;
  }

  .section-body {
    font-size: 0.95rem;
    line-height: 1.7;
    color: #4A5568;
  }

  .sch-stats {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1px;
    background: #E2ECF5;
    border-radius: 8px;
    overflow: hidden;
  }

  .sch-stat {
    background: #ffffff;
    padding: 2rem 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  .sch-stat .n {
    font-family: var(--font-display);
    font-size: 2.4rem;
    color: #4AB3D9;
    line-height: 1;
  }

  .sch-stat .l {
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #8FA3BF;
  }

  .divider {
    width: 100%;
    height: 1px;
    background: #E2ECF5;
    margin-bottom: 4rem;
  }

  /* SLIDER */
  .slider {
    position: relative;
    overflow: hidden;
    border-radius: 8px;
  }

  .slider-track {
    display: flex;
    transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
  }

  .slide {
    min-width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 480px;
    border-radius: 8px;
    overflow: hidden;
  }

  .slide-image {
    position: relative;
    background: linear-gradient(135deg, #0D1B3E 0%, #163060 100%);
    overflow: hidden;
  }

  .slide-image img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top;
    z-index: 1;
  }

  .slide-avatar {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: var(--font-display);
    font-size: 6rem;
    color: rgba(255,255,255,0.1);
    z-index: 0;
  }

  .slide-info {
    background: #0D1B3E;
    padding: 4rem 3.5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 1.5rem;
  }

  .slide-school {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #4AB3D9;
  }

  .slide-name {
    font-family: var(--font-display);
    font-size: clamp(2rem, 3.5vw, 3rem);
    text-transform: uppercase;
    color: #ffffff;
    line-height: 1.0;
    letter-spacing: -0.01em;
  }

  .slide-quote {
    font-size: 1rem;
    line-height: 1.8;
    color: rgba(255,255,255,0.55);
    font-style: italic;
    border-left: 2px solid #4AB3D9;
    padding-left: 1.2rem;
  }

  /* DOTS */
  .slider-dots {
    display: flex;
    justify-content: center;
    gap: 0.6rem;
    margin-top: 2rem;
  }

  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #CBD5E0;
    border: none;
    cursor: pointer;
    transition: background 0.3s, transform 0.3s;
    padding: 0;
  }

  .dot.active {
    background: #4AB3D9;
    transform: scale(1.3);
  }

  @media (max-width: 768px) {
    .sch-header { grid-template-columns: 1fr; }
    .sch-stats { grid-template-columns: 1fr 1fr; }
    .slide { grid-template-columns: 1fr; min-height: auto; }
    .slide-image { height: 300px; }
    .slide-info { padding: 2.5rem 2rem; }
  }
</style>