<section class="coach section-pad" id="coach">
  <div class="container">
    <div class="coach-grid">

      <!-- LEFT: Copy -->
      <div class="coach-copy reveal">
        <div class="section-label">Leadership</div>
        <h2 class="section-title">Led By<br>The Best.</h2>
        <p class="section-body">
          Our coaching staff brings decades of international playing and coaching experience across Europe, North America, and the Caribbean. Every coach at AIA holds UEFA or AFC licensing at the A-License level or above.
        </p>

        <div class="coach-stats">
          <div class="coach-stat">
            <span class="n">20+</span>
            <span class="l">Years Coaching</span>
          </div>
          <div class="coach-stat">
            <span class="n">3</span>
            <span class="l">UEFA Licenses</span>
          </div>
          <div class="coach-stat">
            <span class="n">12</span>
            <span class="l">Nations Coached</span>
          </div>
        </div>

        <div class="achievements">
          <div class="achievement">Former professional player — Caribbean Premier League</div>
          <div class="achievement">UEFA A License — Head of Academy Recruitment</div>
          <div class="achievement">CONCACAF Youth Championship coaching staff (2018, 2022)</div>
          <div class="achievement">Placed athletes at Brooklyn College, Georgetown, UCLA, and more</div>
          <div class="achievement">Nationally certified sports performance & S&C specialist</div>
        </div>
      </div>

      <!-- RIGHT: Image -->
      <div class="coach-image-wrap reveal">
        <div class="coach-image-box">
          <img src="/images/coach.jpeg" alt="Head Coach" />
        </div>
        <div class="coach-badge">
          <span class="big">Head</span>
          <span class="small">Coach</span>
        </div>
      </div>

    </div>
  </div>
</section>

<style>
  .coach {
    background: #0D1B3E;
  }

  .coach-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6vw;
    align-items: stretch;
  }

  .coach-copy {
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
    color: #ffffff;
    line-height: 1.05;
    text-transform: uppercase;
    letter-spacing: -0.01em;
    margin-bottom: 1rem;
  }

  .section-body {
    font-size: 0.95rem;
    line-height: 1.7;
    color: rgba(255,255,255,0.55);
    margin-bottom: 2rem;
  }

  .coach-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1px;
    background: rgba(74,179,217,0.15);
    border-radius: 6px;
    overflow: hidden;
    margin-bottom: 2rem;
  }

  .coach-stat {
    background: rgba(18, 35, 84, 0.6);
    padding: 1.2rem 1rem;
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
    text-align: center;
  }

  .coach-stat .n {
    font-family: var(--font-display);
    font-size: 1.8rem;
    color: #4AB3D9;
    line-height: 1;
  }

  .coach-stat .l {
    font-size: 0.65rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: rgba(255,255,255,0.35);
  }

  .achievements {
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
  }

  .achievement {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    font-size: 0.88rem;
    color: rgba(255,255,255,0.55);
    line-height: 1.5;
  }

  .achievement::before {
    content: '';
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #4AB3D9;
    flex-shrink: 0;
  }

  /* RIGHT: Image */
  .coach-image-wrap {
    position: relative;
  }

  .coach-image-box {
    width: 100%;
    height: 100%;
    min-height: 500px;
    border-radius: 8px;
    overflow: hidden;
    background: linear-gradient(135deg, #122354 0%, #1a3a6b 100%);
  }

  .coach-image-box img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top;
  }

  .coach-badge {
    position: absolute;
    bottom: -1.5rem;
    left: -1.5rem;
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

  .coach-badge .big {
    font-family: var(--font-display);
    font-size: 1rem;
    color: #0D1B3E;
    line-height: 1;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .coach-badge .small {
    font-size: 0.58rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #0D1B3E;
    opacity: 0.75;
  }

  @media (max-width: 768px) {
    .coach-grid { grid-template-columns: 1fr; }
    .coach-image-wrap { order: -1; }
    .coach-image-box { min-height: 340px; height: 340px; }
    .coach-badge { left: auto; right: -1rem; bottom: -1rem; width: 100px; height: 100px; }
    .coach-stats { grid-template-columns: repeat(3, 1fr); }
  }
</style>