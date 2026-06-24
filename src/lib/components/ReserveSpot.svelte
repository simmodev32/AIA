<script>
  let form = $state({
    name: '',
    email: '',
    phone: '',
    age: '',
    program: '',
    message: ''
  });

  let submitted = $state(false);
  let loading = $state(false);

  function handleSubmit(e) {
    e.preventDefault();
    loading = true;
    setTimeout(() => {
      loading = false;
      submitted = true;
    }, 1200);
  }
</script>

<section class="reserve section-pad" id="contact">
  <div class="container">
    <div class="reserve-grid">

      <!-- LEFT: Copy -->
      <div class="reserve-copy reveal">
        <div class="section-label">Limited Spots Available</div>
        <h2 class="section-title">Reserve<br>Your Spot.</h2>
        <p class="section-body">
          Applications are open for the upcoming term. We keep our groups small to ensure every athlete gets the attention they deserve. Secure your place before spots fill up.
        </p>

        <div class="reserve-points">
          <div class="point">
            <div class="point-icon">
              <svg viewBox="0 0 18 18" fill="none" width="18" height="18">
                <path d="M3 9l4 4 8-8" stroke="#4AB3D9" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <div>
              <h4>Free Initial Assessment</h4>
              <p>Every new athlete gets a full skills assessment before joining.</p>
            </div>
          </div>
          <div class="point">
            <div class="point-icon">
              <svg viewBox="0 0 18 18" fill="none" width="18" height="18">
                <path d="M3 9l4 4 8-8" stroke="#4AB3D9" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <div>
              <h4>Programs for Ages 5–21</h4>
              <p>Male and female tracks across all age groups and skill levels.</p>
            </div>
          </div>
          <div class="point">
            <div class="point-icon">
              <svg viewBox="0 0 18 18" fill="none" width="18" height="18">
                <path d="M3 9l4 4 8-8" stroke="#4AB3D9" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <div>
              <h4>Scholarship Pathway Support</h4>
              <p>Dedicated recruitment guidance for athletes targeting US universities.</p>
            </div>
          </div>
          <div class="point">
            <div class="point-icon">
              <svg viewBox="0 0 18 18" fill="none" width="18" height="18">
                <path d="M3 9l4 4 8-8" stroke="#4AB3D9" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <div>
              <h4>Response Within 24 Hours</h4>
              <p>Our team will get back to you quickly to confirm your spot.</p>
            </div>
          </div>
        </div>
      </div>

      <!-- RIGHT: Form -->
      <div class="form-wrap reveal">
        {#if submitted}
          <div class="form-success">
            <div class="success-icon">
              <svg viewBox="0 0 40 40" fill="none" width="40" height="40">
                <circle cx="20" cy="20" r="19" stroke="#4AB3D9" stroke-width="1.5"/>
                <path d="M12 20l6 6 10-12" stroke="#4AB3D9" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <h3>You're on the list.</h3>
            <p>We've received your application and will be in touch within 24 hours.</p>
          </div>
        {:else}
          <form onsubmit={handleSubmit}>
            <div class="form-row">
              <div class="form-group">
                <label for="name">Full Name</label>
                <input
                  id="name"
                  type="text"
                  placeholder="John Smith"
                  bind:value={form.name}
                  required
                />
              </div>
              <div class="form-group">
                <label for="email">Email Address</label>
                <input
                  id="email"
                  type="email"
                  placeholder="john@email.com"
                  bind:value={form.email}
                  required
                />
              </div>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="phone">Phone Number</label>
                <input
                  id="phone"
                  type="tel"
                  placeholder="+1 868 000 0000"
                  bind:value={form.phone}
                />
              </div>
              <div class="form-group">
                <label for="age">Athlete Age</label>
                <input
                  id="age"
                  type="number"
                  placeholder="e.g. 14"
                  min="5"
                  max="21"
                  bind:value={form.age}
                  required
                />
              </div>
            </div>

            <div class="form-group">
              <label for="program">Program of Interest</label>
              <select id="program" bind:value={form.program} required>
                <option value="" disabled selected>Select a program</option>
                <option value="youth">Youth Foundation (Ages 8–12)</option>
                <option value="junior">Junior Elite (Ages 13–15)</option>
                <option value="academy">Academy Elite (Ages 16–19)</option>
                <option value="womens">Women's Elite</option>
                <option value="global">Global Pathway</option>
                <option value="gk">Goalkeeper Academy</option>
              </select>
            </div>

            <div class="form-group">
              <label for="message">Additional Info <span class="optional">(optional)</span></label>
              <textarea
                id="message"
                rows="4"
                placeholder="Tell us a bit about the athlete — position, experience, goals..."
                bind:value={form.message}
              ></textarea>
            </div>

            <button type="submit" class="submit-btn" disabled={loading}>
              {#if loading}
                <span class="spinner"></span>
                Submitting...
              {:else}
                Reserve My Spot
                <svg viewBox="0 0 16 16" fill="none" width="16" height="16">
                  <path d="M3 8h10M9 4l4 4-4 4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              {/if}
            </button>
          </form>
        {/if}
      </div>

    </div>
  </div>
</section>

<style>
  .reserve {
    background: #0D1B3E;
  }

  .reserve-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6vw;
    align-items: center;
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
    margin-bottom: 2.5rem;
  }

  .reserve-points {
    display: flex;
    flex-direction: column;
    gap: 1.4rem;
  }

  .point {
    display: flex;
    align-items: flex-start;
    gap: 1rem;
  }

  .point-icon {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    background: rgba(74,179,217,0.1);
    border: 1px solid rgba(74,179,217,0.2);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }

  .point h4 {
    font-family: var(--font-display);
    font-size: 0.9rem;
    text-transform: uppercase;
    color: #ffffff;
    letter-spacing: 0.02em;
    margin-bottom: 0.2rem;
  }

  .point p {
    font-size: 0.82rem;
    color: rgba(255,255,255,0.45);
    line-height: 1.5;
  }

  /* FORM */
  .form-wrap {
    background: #ffffff;
    border-radius: 8px;
    padding: 2.5rem;
  }

  form {
    display: flex;
    flex-direction: column;
    gap: 1.2rem;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  label {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #0D1B3E;
  }

  .optional {
    font-weight: 400;
    text-transform: none;
    letter-spacing: 0;
    color: #8FA3BF;
    font-size: 0.7rem;
  }

  input,
  select,
  textarea {
    font-family: var(--font-body);
    font-size: 0.9rem;
    color: #0D1B3E;
    background: #F4F7FA;
    border: 1px solid #E2ECF5;
    border-radius: 4px;
    padding: 0.75rem 1rem;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
  }

  input:focus,
  select:focus,
  textarea:focus {
    border-color: #4AB3D9;
  }

  textarea {
    resize: none;
  }

  select {
    appearance: none;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath d='M2 4l4 4 4-4' stroke='%238FA3BF' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round' fill='none'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 1rem center;
    padding-right: 2.5rem;
    cursor: pointer;
  }

  .submit-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    background: #4AB3D9;
    color: #0D1B3E;
    font-family: var(--font-body);
    font-size: 0.85rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 16px 32px;
    border-radius: 4px;
    border: none;
    cursor: pointer;
    transition: background 0.2s, transform 0.2s;
    width: 100%;
    margin-top: 0.4rem;
  }

  .submit-btn:hover:not(:disabled) {
    background: #7DCCE8;
    transform: translateY(-2px);
  }

  .submit-btn:disabled {
    opacity: 0.7;
    cursor: not-allowed;
  }

  .spinner {
    width: 14px;
    height: 14px;
    border: 2px solid rgba(13,27,62,0.3);
    border-top-color: #0D1B3E;
    border-radius: 50%;
    animation: spin 0.7s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  /* SUCCESS */
  .form-success {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 3rem 2rem;
    gap: 1.2rem;
    min-height: 300px;
  }

  .form-success h3 {
    font-family: var(--font-display);
    font-size: 1.8rem;
    text-transform: uppercase;
    color: #0D1B3E;
    letter-spacing: 0.02em;
  }

  .form-success p {
    font-size: 0.9rem;
    color: #5A6A80;
    line-height: 1.6;
    max-width: 280px;
  }

  @media (max-width: 768px) {
    .reserve-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .form-wrap { padding: 2rem 1.5rem; }
  }
</style>