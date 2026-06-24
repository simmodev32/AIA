<script>
  const programs = [
    {
      tag: 'Ages 8–12',
      name: 'Youth Foundation',
      description: 'Building the fundamentals of movement, technical skill, and love for the game. Co-ed program with a focus on play-based learning and motor development.',
      gender: 'Co-Ed',
      type: 'Year-Round'
    },
    {
      tag: 'Ages 13–15',
      name: 'Junior Elite',
      description: 'Advanced technical and tactical development. Competitive fixtures and regional exposure for serious young athletes with dedicated Boys & Girls tracks.',
      gender: 'Boys & Girls',
      type: 'Competitive'
    },
    {
      tag: 'Ages 16–19',
      name: 'Academy Elite',
      description: 'Pre-professional preparation with full scholarship pathway support. High-intensity training, film analysis, and direct college recruitment guidance.',
      gender: 'Boys & Girls',
      type: 'Scholarship Track'
    },
    {
      tag: "Women's Program",
      name: "Women's Elite",
      description: "Dedicated women's development pathway with targeted recruitment to top NCAA D1 and D2 programs across the United States.",
      gender: 'Girls / Women',
      type: 'NCAA Focus'
    },
    {
      tag: 'International',
      name: 'Global Pathway',
      description: 'For international athletes seeking US university pathways. Includes visa support, housing coordination, and full academic integration assistance.',
      gender: 'Co-Ed',
      type: 'Visa Support'
    },
    {
      tag: 'Specialist',
      name: 'Goalkeeper Academy',
      description: 'Position-specific intensive training delivered by professional-level GK coaches. Available as a standalone or add-on to any main program.',
      gender: 'Co-Ed',
      type: 'All Ages'
    }
  ];
</script>

<section class="programs section-pad" id="programs">
  <div class="container">

    <div class="programs-header reveal">
      <div class="header-left">
        <div class="section-label">Pathways</div>
        <h2 class="section-title">Our Programs.</h2>
      </div>
      <p class="header-body">
        Tailored development tracks for every age group and gender — from grassroots academies to elite pre-professional squads.
      </p>
    </div>

    <div class="programs-grid">
      {#each programs as program, i}
        <div class="program-card reveal">
          <div class="card-top">
            <span class="card-tag">{program.tag}</span>
            <h3 class="card-name">{program.name}</h3>
            <p class="card-description">{program.description}</p>
          </div>
          <div class="card-bottom">
            <span class="chip">
              <svg viewBox="0 0 12 12" fill="none" width="11" height="11">
                <circle cx="6" cy="4" r="2" stroke="currentColor" stroke-width="1.2"/>
                <path d="M2 10c0-2.2 1.8-4 4-4s4 1.8 4 4" stroke="currentColor" stroke-width="1.2" stroke-linecap="round"/>
              </svg>
              {program.gender}
            </span>
            <span class="chip">
              <svg viewBox="0 0 12 12" fill="none" width="11" height="11">
                <path d="M2 6l3 3 5-5" stroke="currentColor" stroke-width="1.3" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
              {program.type}
            </span>
          </div>
        </div>
      {/each}
    </div>

  </div>
</section>

<style>
  .programs {
    background: #ffffff;
  }

  .programs-header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 3rem;
    margin-bottom: 3.5rem;
    flex-wrap: wrap;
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
  }

  .header-body {
    font-size: 0.95rem;
    line-height: 1.7;
    color: #4A5568;
    max-width: 380px;
    padding-bottom: 0.4rem;
  }

  /* GRID */
  .programs-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5px;
    background: #E2ECF5;
    border-radius: 8px;
    overflow: hidden;
    border: 1px solid #E2ECF5;
  }

  .program-card {
    background: #ffffff;
    padding: 2.5rem 2rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 280px;
    position: relative;
    transition: background 0.25s;
    cursor: default;
  }

  .program-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: #4AB3D9;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }

  .program-card:hover {
    background: #F4F7FA;
  }

  .program-card:hover::before {
    transform: scaleX(1);
  }

  .card-top {
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
    flex: 1;
  }

  .card-tag {
    display: inline-block;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #4AB3D9;
    background: rgba(74,179,217,0.1);
    border-radius: 3px;
    padding: 4px 10px;
    align-self: flex-start;
  }

  .card-name {
    font-family: var(--font-display);
    font-size: 1.5rem;
    text-transform: uppercase;
    color: #0D1B3E;
    line-height: 1.05;
    letter-spacing: 0.01em;
  }

  .card-description {
    font-size: 0.84rem;
    color: #5A6A80;
    line-height: 1.65;
    flex: 1;
    margin-top: 0.4rem;
  }

  .card-bottom {
    display: flex;
    gap: 0.8rem;
    flex-wrap: wrap;
    margin-top: 1.8rem;
    padding-top: 1.2rem;
    border-top: 1px solid #E2ECF5;
  }

  .chip {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.06em;
    color: #8FA3BF;
  }

  @media (max-width: 1024px) {
    .programs-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 600px) {
    .programs-grid { grid-template-columns: 1fr; }
    .programs-header { flex-direction: column; align-items: flex-start; gap: 1rem; }
    .header-body { max-width: 100%; }
  }
</style>