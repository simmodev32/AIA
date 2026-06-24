<script>
  const features = [
    {
      name: 'Fundamentals',
      description: 'Getting children on the ball early to build a love for the game while developing motor skills.'
    },
    {
      name: 'Skill Assessment',
      description: 'Evaluation of each player\'s current skill level through dribbling, passing, and shooting drills.'
    },
    {
      name: 'Expert Coaches',
      description: 'Our coaches focus on age and development stages, creating engaging sessions to promote growth.'
    },
    {
      name: 'Team Building',
      description: 'Interactive games and activities designed to promote teamwork, communication and leadership.'
    },
    {
      name: 'AIA Worldwide',
      description: 'International competitions at every age group to gain exposure for our young players globally.'
    },
    {
      name: 'Full Pathway',
      description: 'A connected pathway from ages 5–21 with exit routes to Senior Football and US Scholarships.'
    }
  ];
</script>

<section class="features section-pad" id="features">
  <div class="container">

    <div class="features-header reveal">
      <div class="section-label">Why AIA</div>
      <h2 class="section-title">Built Different.<br>Built For You.</h2>
    </div>

    <div class="features-grid">
      {#each features as feature, i}
        <div class="feature-card reveal">
          <div class="card-top">
            <span class="card-number">0{i + 1}</span>
            <h3 class="card-name">{feature.name}</h3>
          </div>
          <div class="card-bottom">
            <p class="card-description">{feature.description}</p>
          </div>
        </div>
      {/each}
    </div>

  </div>
</section>

<style>
  .features {
    background: #0D1B3E;
  }

  .features-header {
    margin-bottom: 3.5rem;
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
    font-size: clamp(2rem, 4vw, 3.5rem);
    color: #ffffff;
    line-height: 1.0;
    text-transform: uppercase;
    letter-spacing: -0.01em;
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5px;
    background: rgba(74, 179, 217, 0.12);
    border-radius: 8px;
    overflow: hidden;
  }

  .feature-card {
    background: #122354;
    padding: 2.5rem 2rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 240px;
    position: relative;
    transition: background 0.25s;
    cursor: default;
  }

  .feature-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 3px;
    background: #4AB3D9;
    transform: scaleX(0);
    transform-origin: left;
    transition: transform 0.3s;
  }

  .feature-card:hover {
    background: #163060;
  }

  .feature-card:hover::before {
    transform: scaleX(1);
  }

  .card-top {
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }

  .card-number {
    font-family: var(--font-display);
    font-size: 0.75rem;
    color: #4AB3D9;
    letter-spacing: 0.12em;
    opacity: 0.6;
  }

  .card-name {
    font-family: var(--font-display);
    font-size: 1.4rem;
    text-transform: uppercase;
    color: #ffffff;
    line-height: 1.05;
    letter-spacing: 0.01em;
  }

  .card-bottom {
    margin-top: 2rem;
  }

  .card-description {
    font-size: 0.85rem;
    color: rgba(255, 255, 255, 0.5);
    line-height: 1.6;
  }

  @media (max-width: 1024px) {
    .features-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 600px) {
    .features-grid { grid-template-columns: 1fr; }
  }
</style>