<style>
:root {
  color-scheme: light;
  --ink: #172027;
  --muted: #65717c;
  --line: #d9e2ea;
  --panel: #f7fafc;
  --accent: #0078c8;
  --accent-dark: #045f9e;
  --green: #16a16c;
}

.page-header {
  background: linear-gradient(135deg, #111820 0%, #17324a 46%, #0b6fae 100%);
}

.main-content {
  max-width: 1120px;
  color: var(--ink);
}

.main-content h1,
.main-content h2,
.main-content h3 {
  color: var(--ink);
}

.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.02fr) minmax(300px, 0.98fr);
  gap: 42px;
  align-items: center;
  padding: 42px 0 58px;
}

.hero h1 {
  margin: 0 0 18px;
  font-size: clamp(2.5rem, 6vw, 4.9rem);
  line-height: 0.98;
  letter-spacing: 0;
}

.lede {
  margin: 0 0 26px;
  max-width: 680px;
  color: var(--muted);
  font-size: 1.18rem;
  line-height: 1.65;
}

.store-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 14px;
  margin: 30px 0 22px;
}

.store-row a {
  display: inline-flex;
  align-items: center;
  min-height: 56px;
}

.store-row img {
  display: block;
  height: 54px;
  width: auto;
  border: 0;
}

.google-badge {
  height: 70px !important;
  margin: -8px 0;
}

.hero-visual {
  position: relative;
  min-height: 520px;
}

.phone-stack {
  position: relative;
  height: 520px;
}

.phone-stack img {
  position: absolute;
  width: min(72%, 310px);
  border-radius: 26px;
  box-shadow: 0 24px 70px rgba(23, 32, 39, 0.22);
  background: #101820;
}

.phone-stack img:first-child {
  right: 18px;
  top: 0;
  z-index: 2;
}

.phone-stack img:last-child {
  left: 0;
  bottom: 0;
  transform: rotate(-4deg);
  z-index: 1;
}

.stat-strip {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1px;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: var(--line);
  margin: 10px 0 48px;
}

.stat {
  padding: 20px;
  background: #ffffff;
}

.stat strong {
  display: block;
  color: var(--ink);
  font-size: 1rem;
}

.stat span {
  display: block;
  margin-top: 6px;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.45;
}

.section-band {
  margin: 44px 0;
  padding: 34px;
  border: 1px solid var(--line);
  border-radius: 22px;
  background: var(--panel);
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin-top: 22px;
}

.feature {
  padding: 22px;
  border: 1px solid var(--line);
  border-radius: 16px;
  background: #ffffff;
}

.feature h3 {
  margin: 0 0 8px;
  font-size: 1.08rem;
}

.feature p {
  margin: 0;
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.55;
}

.screenshot-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin: 30px 0 52px;
}

.screenshot-card {
  margin: 0;
  padding: 14px;
  border: 1px solid var(--line);
  border-radius: 18px;
  background: #ffffff;
  box-shadow: 0 10px 34px rgba(23, 32, 39, 0.08);
}

.screenshot-card img {
  display: block;
  width: 100%;
  border-radius: 13px;
}

.screenshot-card figcaption {
  margin-top: 12px;
  color: var(--muted);
  font-size: 0.9rem;
  text-align: center;
}

.requirements {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(260px, 0.55fr);
  gap: 24px;
  align-items: start;
}

.notice {
  padding: 18px 20px;
  border-left: 4px solid var(--accent);
  border-radius: 10px;
  background: #eef7fd;
  color: #20465e;
}

.disclaimer {
  margin-top: 18px;
  color: var(--muted);
  font-size: 0.95rem;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin: 44px 0 10px;
  color: var(--muted);
}

.footer-links a {
  color: var(--accent-dark);
}

@media (max-width: 840px) {
  .hero,
  .requirements {
    grid-template-columns: 1fr;
  }

  .hero {
    padding-top: 22px;
  }

  .hero-visual {
    min-height: 420px;
  }

  .phone-stack {
    height: 420px;
  }

  .phone-stack img {
    width: min(68%, 250px);
  }

  .stat-strip,
  .feature-grid,
  .screenshot-grid {
    grid-template-columns: 1fr;
  }

  .section-band {
    padding: 24px;
  }
}
</style>

<section class="hero">
  <div>
    <h1>Tune VNM SimCenter controls from your rig.</h1>
    <p class="lede">VNM Companion gives you fast access to VNM SimCenter controls from your iPhone, iPad, or Android device while you are already seated at the wheel.</p>
    <p class="lede">Scan your local network, connect to the PC running SimCenter, and adjust wheelbase, force feedback, pedal, handbrake, game, and profile controls without returning to the Windows desktop.</p>
    <div class="store-row" aria-label="Download links">
      <a href="https://apps.apple.com/app/id6761439162" aria-label="Download VNM Companion on the App Store">
        <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store">
      </a>
      <a href="https://play.google.com/store/apps/details?id=com.gabrieledintino.vnmmobilecompanion" aria-label="Get VNM Companion on Google Play">
        <img class="google-badge" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play">
      </a>
    </div>
  </div>
  <div class="hero-visual" aria-hidden="true">
    <div class="phone-stack">
      <img src="assets/screenshots/discovery.png" alt="">
      <img src="assets/screenshots/basic.png" alt="">
    </div>
  </div>
</section>

<div class="stat-strip" aria-label="Supported workflows">
  <div class="stat"><strong>Local network</strong><span>Find SimCenter on the LAN or enter the PC host manually.</span></div>
  <div class="stat"><strong>Focused controls</strong><span>Basic, Advanced, Game, Devices, and profile tools stay close at hand.</span></div>
  <div class="stat"><strong>No cloud account</strong><span>The app works with your local SimCenter setup and does not collect personal data.</span></div>
</div>

## Keep hardware tuning within reach

VNM Companion mirrors the controls you need most during a sim-racing session. Values refresh from SimCenter, profile switching remains available, and manual connection tools are there when discovery cannot see the PC.

<div class="feature-grid">
  <div class="feature">
    <h3>Connect quickly</h3>
    <p>Discover SimCenter on your LAN or connect manually by host when your network needs a direct path.</p>
  </div>
  <div class="feature">
    <h3>Tune the wheel</h3>
    <p>Adjust steering range, overall gain, filters, and force feedback feel without leaving the cockpit.</p>
  </div>
  <div class="feature">
    <h3>Balance each setup</h3>
    <p>Fine-tune game effect gains, pedal and handbrake deadzones, devices, and supported profiles.</p>
  </div>
</div>

## Screenshots

<div class="screenshot-grid">
  <figure class="screenshot-card">
    <img src="assets/screenshots/discovery.png" alt="VNM Companion discovery and manual connection screen">
    <figcaption>Find SimCenter fast</figcaption>
  </figure>
  <figure class="screenshot-card">
    <img src="assets/screenshots/basic.png" alt="Basic wheelbase controls in VNM Companion">
    <figcaption>Adjust core wheelbase controls</figcaption>
  </figure>
  <figure class="screenshot-card">
    <img src="assets/screenshots/advanced.png" alt="Advanced force feedback controls in VNM Companion">
    <figcaption>Fine-tune force feedback</figcaption>
  </figure>
  <figure class="screenshot-card">
    <img src="assets/screenshots/game.png" alt="Game effect gain controls in VNM Companion">
    <figcaption>Balance game effects</figcaption>
  </figure>
  <figure class="screenshot-card">
    <img src="assets/screenshots/devices.png" alt="Device controls for pedals and handbrake in VNM Companion">
    <figcaption>Configure pedals and handbrake</figcaption>
  </figure>
  <figure class="screenshot-card">
    <img src="assets/screenshots/profile-switcher.png" alt="Profile switcher in VNM Companion">
    <figcaption>Switch driving profiles</figcaption>
  </figure>
</div>

<section class="section-band requirements">
  <div>
    <h2>Requirements</h2>
    <p>VNM SimCenter must be running on a Windows PC on the same local network with the local automation API available. VNM Companion is an independent companion controller for local hardware tuning and does not replace SimCenter on the PC.</p>
    <p class="disclaimer">VNM Companion is not officially affiliated with, endorsed by, or sponsored by VNM Simulation.</p>
  </div>
  <div class="notice">
    <strong>Review or demo mode</strong><br>
    If you do not have a SimCenter setup available, enter <code>mock</code> in place of the IP address and tap <strong>Connect manually</strong> to explore the app with mock data.
  </div>
</section>

<div class="footer-links">
  <a href="privacy-policy.html">Privacy Policy</a>
  <span>VNM Companion for iPhone, iPad, and Android.</span>
</div>
