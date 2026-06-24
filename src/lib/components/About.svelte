<script>
</script>

<section class="about section-pad" id="about">
  <div class="container">
    <div class="about-grid">

      <!-- LEFT: Image -->
      <div class="about-image-wrap reveal">
        <div class="about-image-box">
          <img src="/images/about.png" alt="AIA Training" />
        </div>
        <div class="about-badge">
          <span class="big">15+</span>
          <span class="small">Years<br>Elite Dev.</span>
        </div>
      </div>

      <!-- RIGHT: Copy -->
      <div class="about-copy reveal">
        <div class="section-label">Who We Are</div>
        <h2 class="section-title">Shaping Athletes.<br>Shaping Futures.</h2>
        <p class="section-body">
          Athletic International Academy is a premier sports development institution dedicated to nurturing world-class athletes. We combine elite technical training with rigorous academic support, preparing student-athletes to compete and succeed on the global stage.
        </p>
        <div class="pillars">
          <div class="pillar">
            <h4>Elite Coaching</h4>
            <p>UEFA & AFC licensed coaches with international playing and coaching experience.</p>
          </div>
          <div class="pillar">
            <h4>Academic Focus</h4>
            <p>Structured study programs aligned with elite training schedules.</p>
          </div>
          <div class="pillar">
            <h4>Global Network</h4>
            <p>Direct relationships with university programs across North America and Europe.</p>
          </div>
          <div class="pillar">
            <h4>Full Pathway</h4>
            <p>From grassroots development through to scholarship placement and beyond.</p>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<style>
  .about {
    background: #ffffff;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6vw;
    align-items: stretch;
  }

  .about-image-wrap {
    position: relative;
  }

  .about-image-box {
    width: 100%;
    height: 100%;
    min-height: 500px;
    border-radius: 8px;
    overflow: hidden;
    background: linear-gradient(135deg, #0D1B3E 0%, #1a3a6b 100%);
  }

  .about-image-box img {
    width: 100%;
    height: 100%;
    object-fit: fit;
  }

  .about-badge {
    position: absolute;
    bottom: -1.5rem;
    right: -1.5rem;
    width: 120px;
    height: 120px;
    background: #4AB3D9;
    border-radius: 50%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    box-shadow: 0 8px 32px rgba(74,179,217,0.4);
  }

  .about-badge .big {
    font-family: var(--font-display);
    font-size: 2rem;
    color: #0D1B3E;
    line-height: 1;
  }

  .about-badge .small {
    font-size: 0.58rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #0D1B3E;
    opacity: 0.75;
  }

  .about-copy {
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 1rem 0;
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
    font-size: clamp(1.8rem, 3vw, 2.6rem);
    color: #0D1B3E;
    line-height: 1.05;
    text-transform: uppercase;
    letter-spacing: -0.01em;
    margin-bottom: 1rem;
  }

  .section-body {
    font-size: 0.95rem;
    line-height: 1.7;
    color: #4A5568;
    margin-bottom: 1.8rem;
  }

  .pillars {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .pillar {
    background: #ffffff;
    border: 1px solid #E2ECF5;
    border-left: 3px solid #4AB3D9;
    border-radius: 6px;
    padding: 1rem 1.2rem;
  }

  .pillar h4 {
    font-family: var(--font-display);
    font-size: 0.88rem;
    text-transform: uppercase;
    color: #0D1B3E;
    margin-bottom: 0.3rem;
    letter-spacing: 0.02em;
  }

  .pillar p {
    font-size: 0.8rem;
    color: #5A6A80;
    line-height: 1.5;
  }

  @media (max-width: 768px) {
    .about-grid { grid-template-columns: 1fr; }
    .about-image-box { min-height: 340px; height: 340px; }
    .about-badge { width: 100px; height: 100px; }
    .about-badge .big { font-size: 1.8rem; }
    .pillars { grid-template-columns: 1fr; }
  }
</style>