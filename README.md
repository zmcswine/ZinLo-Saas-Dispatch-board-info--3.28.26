<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Zinfinite Logistics | Enterprise Dispatch Platform</title>
    <meta
      name="description"
      content="Zinfinite Logistics is the enterprise dispatch platform for admins, dispatchers, drivers, and brokers—combining dispatch, proof workflows, analytics, and automation in one system."
    />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div class="site-shell">
      <header class="topbar">
        <a class="brand" href="#top" aria-label="Zinfinite Logistics">
          <img src="assets/logo.png" alt="Zinfinite Logistics logo" />
          <span>Zinfinite Logistics</span>
        </a>
        <nav class="nav">
          <a href="#features">Features</a>
          <a href="#roles">Users</a>
          <a href="#pricing">Pricing</a>
          <a href="deck.html">Pitch Deck</a>
          <a class="button button-ghost" href="#demo">Book Demo</a>
        </nav>
      </header>

      <main id="top">
        <section class="hero section">
          <div class="hero-copy">
            <span class="eyebrow">Enterprise SaaS for modern trucking operations</span>
            <h1>Run your entire logistics operation on one platform.</h1>
            <p class="lead">
              Dispatch faster, capture proof at pickup and delivery, notify brokers automatically,
              and make smarter decisions with real-time analytics.
            </p>
            <div class="hero-actions">
              <a class="button" href="#demo">Get a Demo</a>
              <a class="button button-ghost" href="#pricing">See Pricing</a>
            </div>
            <ul class="inline-points">
              <li>Multi-tenant</li>
              <li>Driver workflow automation</li>
              <li>Broker portal</li>
              <li>Weekly analytics emails</li>
            </ul>
          </div>
          <div class="hero-visual" aria-hidden="true">
            <div class="dashboard-mock">
              <div class="mock-top">
                <span></span><span></span><span></span>
              </div>
              <div class="mock-grid">
                <article class="metric-card highlight">
                  <h3>$184,320</h3>
                  <p>Revenue this month</p>
                </article>
                <article class="metric-card">
                  <h3>96.4%</h3>
                  <p>On-time delivery</p>
                </article>
                <article class="metric-card tall">
                  <div class="chart-bars">
                    <span style="height: 44%"></span>
                    <span style="height: 68%"></span>
                    <span style="height: 58%"></span>
                    <span style="height: 82%"></span>
                    <span style="height: 90%"></span>
                  </div>
                  <p>Analytics dashboard</p>
                </article>
                <article class="metric-card workflow-card">
                  <div class="workflow-step complete">Pickup proof uploaded</div>
                  <div class="workflow-step current">Broker auto-notified</div>
                  <div class="workflow-step">POD pending</div>
                </article>
              </div>
            </div>
          </div>
        </section>

        <section class="stats section">
          <div class="stat">
            <strong>1 platform</strong>
            <span>for dispatch, driver proof, broker communication, and analytics</span>
          </div>
          <div class="stat">
            <strong>4 user groups</strong>
            <span>admins, dispatchers, drivers, and brokers all work in sync</span>
          </div>
          <div class="stat">
            <strong>0 manual follow-up</strong>
            <span>for routine pickup and delivery notifications</span>
          </div>
        </section>

        <section id="features" class="section">
          <div class="section-heading">
            <span class="eyebrow">Core platform capabilities</span>
            <h2>Built to feel enterprise from day one.</h2>
            <p>
              Zinfinite combines workflow enforcement, secure document handling, analytics,
              and professional customer communication into one operating system.
            </p>
          </div>
          <div class="feature-grid">
            <article class="feature-card">
              <h3>Smart Dispatch Board</h3>
              <p>Create, assign, and manage loads with tenant-scoped data and status visibility.</p>
            </article>
            <article class="feature-card">
              <h3>Driver Proof Workflow</h3>
              <p>Require trailer photos, BOL uploads, POD uploads, names, and delivery notes.</p>
            </article>
            <article class="feature-card">
              <h3>Automated Broker Notifications</h3>
              <p>Send pickup and delivery proof through email and SMS without manual chasing.</p>
            </article>
            <article class="feature-card">
              <h3>Analytics Dashboard</h3>
              <p>Track revenue, load trends, on-time rate, and performance with CSV/PDF exports.</p>
            </article>
            <article class="feature-card">
              <h3>Broker / Client Portal</h3>
              <p>Give customers shipment visibility and downloadable history in a polished portal.</p>
            </article>
            <article class="feature-card">
              <h3>Enterprise Security</h3>
              <p>Company-locked Firestore and Storage rules protect every tenant’s data.</p>
            </article>
          </div>
        </section>

        <section id="roles" class="section section-alt">
          <div class="section-heading">
            <span class="eyebrow">Value by user type</span>
            <h2>Every user gets clear value, not just access.</h2>
          </div>
          <div class="role-grid">
            <article class="role-card">
              <h3>Admin</h3>
              <ul>
                <li>Full visibility across companies, users, and performance</li>
                <li>Automated weekly reporting and export-ready analytics</li>
                <li>Role-based access and enterprise security controls</li>
              </ul>
            </article>
            <article class="role-card">
              <h3>Dispatcher</h3>
              <ul>
                <li>Faster load assignment with less manual coordination</li>
                <li>Real-time document and status visibility per shipment</li>
                <li>Automatic broker communication on pickup and delivery</li>
              </ul>
            </article>
            <article class="role-card">
              <h3>Driver</h3>
              <ul>
                <li>Guided pickup and delivery workflow with required proof</li>
                <li>Mobile-friendly uploads for BOL, POD, and trailer photos</li>
                <li>Liability protection through name capture and detailed notes</li>
              </ul>
            </article>
            <article class="role-card">
              <h3>Broker / Client</h3>
              <ul>
                <li>Professional updates without calling or emailing dispatch</li>
                <li>Shipment history, downloadable documents, and visibility</li>
                <li>Higher confidence through proof-backed delivery updates</li>
              </ul>
            </article>
          </div>
        </section>

        <section class="section workflow-section">
          <div class="section-heading left-align">
            <span class="eyebrow">Operational workflow</span>
            <h2>From load creation to delivery confirmation.</h2>
          </div>
          <div class="workflow-timeline">
            <div class="timeline-item">
              <span>01</span>
              <div>
                <h3>Dispatcher creates and assigns the load</h3>
                <p>Broker contact info, shipment details, and compliance fields are set once.</p>
              </div>
            </div>
            <div class="timeline-item">
              <span>02</span>
              <div>
                <h3>Driver completes pickup proof</h3>
                <p>Trailer photo, BOL photo, loader name, and pickup notes are required before moving on.</p>
              </div>
            </div>
            <div class="timeline-item">
              <span>03</span>
              <div>
                <h3>System sends automated broker updates</h3>
                <p>Email and SMS notifications confirm pickup with proof attached or linked.</p>
              </div>
            </div>
            <div class="timeline-item">
              <span>04</span>
              <div>
                <h3>Driver completes delivery proof</h3>
                <p>Signed POD, receiver name, and delivery notes trigger final proof and status changes.</p>
              </div>
            </div>
          </div>
        </section>

        <section class="section section-alt testimonial-section">
          <div class="section-heading">
            <span class="eyebrow">Why it wins</span>
            <h2>Looks professional to your customers and works for your team.</h2>
          </div>
          <div class="quote-grid">
            <article class="quote-card">
              <p>
                “Zinfinite turns dispatch, compliance proof, and customer communication into one workflow instead of three disconnected tools.”
              </p>
            </article>
            <article class="quote-card">
              <p>
                “The broker sees proof faster, the dispatcher does less follow-up, and the driver knows exactly what to upload.”
              </p>
            </article>
          </div>
        </section>

        <section id="pricing" class="section pricing-section">
          <div class="section-heading">
            <span class="eyebrow">Simple SaaS pricing</span>
            <h2>Start lean, scale into enterprise.</h2>
          </div>
          <div class="pricing-grid">
            <article class="price-card">
              <h3>Basic</h3>
              <p class="price">$49<span>/mo</span></p>
              <ul>
                <li>Dispatch board</li>
                <li>Driver workflow</li>
                <li>Broker notifications</li>
              </ul>
              <a class="button button-block" href="#demo">Start now</a>
            </article>
            <article class="price-card featured">
              <div class="badge">Most Popular</div>
              <h3>Pro</h3>
              <p class="price">$99<span>/mo</span></p>
              <ul>
                <li>Everything in Basic</li>
                <li>Analytics dashboard</li>
                <li>CSV / PDF exports</li>
                <li>Weekly analytics emails</li>
              </ul>
              <a class="button button-block" href="#demo">Book demo</a>
            </article>
            <article class="price-card">
              <h3>Enterprise</h3>
              <p class="price">$249<span>/mo</span></p>
              <ul>
                <li>Everything in Pro</li>
                <li>Multi-tenant setup</li>
                <li>Broker / client portal</li>
                <li>White-glove onboarding</li>
              </ul>
              <a class="button button-block" href="#demo">Talk sales</a>
            </article>
          </div>
        </section>

        <section id="demo" class="section cta-section">
          <div>
            <span class="eyebrow">Ready to launch?</span>
            <h2>Turn Zinfinite into a sales-ready SaaS website.</h2>
            <p>
              Use this site to sell demos, explain the product, and give prospects a polished
              enterprise-first first impression.
            </p>
          </div>
          <form class="demo-form" onsubmit="return submitDemo(event)">
            <label>
              Name
              <input type="text" name="name" placeholder="Your name" required />
            </label>
            <label>
              Company
              <input type="text" name="company" placeholder="Company name" required />
            </label>
            <label>
              Email
              <input type="email" name="email" placeholder="you@company.com" required />
            </label>
            <button class="button button-block" type="submit">Request Demo</button>
            <p id="form-status" class="form-status"></p>
          </form>
        </section>
      </main>

      <footer class="footer">
        <div>
          <strong>Zinfinite Logistics</strong>
          <p>Enterprise dispatch, proof workflows, analytics, and broker communication.</p>
        </div>
        <div class="footer-links">
          <a href="index.html">Home</a>
          <a href="deck.html">Pitch Deck</a>
          <a href="#demo">Book Demo</a>
        </div>
      </footer>
    </div>

    <script src="script.js"></script>
  </body>
</html>
