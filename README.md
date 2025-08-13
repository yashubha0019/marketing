<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Acme Marketing — Grow Faster</title>
  <meta name="description" content="High-converting landing page for a modern marketing product. Fast, responsive, accessible, and SEO-friendly.">
  <meta property="og:title" content="Acme Marketing — Grow Faster" />
  <meta property="og:description" content="High-converting landing page for a modern marketing product." />
  <meta property="og:type" content="website" />
  <meta name="theme-color" content="#111827" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0b1020; /* deep navy */
      --bg-soft:#0f1730;
      --card:#121a36;
      --muted:#9aa4b2;
      --text:#e6eaf2;
      --brand:#6ee7ff; /* cyan */
      --brand-2:#a78bfa; /* purple */
      --accent:#22cc88; /* green */
      --danger:#ff6b6b;
      --ring: 0 0 0 8px color-mix(in oklab, var(--brand) 22%, transparent);
      --radius: 18px;
      --max: 1200px;
      --shadow: 0 10px 30px rgba(0,0,0,.35), 0 2px 8px rgba(0,0,0,.25);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family:Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      background: radial-gradient(1200px 600px at 80% -10%, rgba(167,139,250,.15), transparent 60%),
                  radial-gradient(1000px 500px at -10% 10%, rgba(110,231,255,.12), transparent 60%),
                  var(--bg);
      color:var(--text);
      line-height:1.6;
      overflow-x:hidden;
    }

    a{color:inherit; text-decoration:none}
    img{max-width:100%; display:block}
    .container{max-width:var(--max); margin-inline:auto; padding:0 20px}

    /* Header */
    header{position:sticky; top:0; z-index:100; backdrop-filter:saturate(140%) blur(8px); background:color-mix(in oklab, var(--bg) 80%, black 0%/0.4); border-bottom:1px solid rgba(255,255,255,.06)}
    .nav{display:flex; align-items:center; justify-content:space-between; height:64px}
    .brand{display:flex; align-items:center; gap:10px; font-weight:800; letter-spacing:.3px}
    .brand .logo{width:28px; height:28px; border-radius:8px; background:linear-gradient(135deg, var(--brand), var(--brand-2)); box-shadow:0 6px 20px rgba(110,231,255,.45)}
    nav ul{list-style:none; display:flex; gap:22px; padding:0; margin:0}
    nav a{opacity:.9}
    nav a:hover{opacity:1}
    .btn{display:inline-flex; align-items:center; justify-content:center; gap:.6rem; padding:12px 18px; border-radius:14px; font-weight:600; border:1px solid rgba(255,255,255,.08); box-shadow:var(--shadow); cursor:pointer; transition:transform .12s ease, box-shadow .2s ease, background .2s ease}
    .btn:hover{transform:translateY(-1px)}
    .btn-primary{background:linear-gradient(135deg, var(--brand), var(--brand-2)); color:#0a0a0a}
    .btn-ghost{background:rgba(255,255,255,.04); color:var(--text)}

    /* Mobile nav */
    .hamburger{display:none; width:44px; height:44px; border-radius:12px; border:1px solid rgba(255,255,255,.08); background:rgba(255,255,255,.04)}
    .mobile-menu{display:none; position:absolute; top:64px; left:0; right:0; background:var(--bg-soft); border-bottom:1px solid rgba(255,255,255,.06)}
    .mobile-menu a{display:block; padding:14px 20px; border-top:1px solid rgba(255,255,255,.05)}

    /* Hero */
    .hero{padding:96px 0 56px; position:relative; overflow:hidden}
    .badge{display:inline-flex; gap:.5rem; align-items:center; padding:6px 10px; border-radius:999px; background:rgba(110,231,255,.12); border:1px solid rgba(110,231,255,.25); color:var(--brand); font-weight:600}
    .hero h1{font-size:clamp(32px, 6vw, 56px); line-height:1.08; margin:16px 0 14px}
    .hero p{font-size:clamp(16px, 2.5vw, 20px); color:var(--muted); max-width:720px}
    .cta{display:flex; gap:12px; align-items:center; margin-top:22px; flex-wrap:wrap}
    .metrics{margin-top:32px; display:grid; grid-template-columns:repeat(3, minmax(0,1fr)); gap:16px; max-width:720px}
    .metric{background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03)); border:1px solid rgba(255,255,255,.08); padding:16px; border-radius:var(--radius)}
    .metric b{font-size:22px}

    /* Social proof */
    .logos{padding:28px 0 6px; opacity:.85}
    .logos .row{display:flex; gap:28px; flex-wrap:wrap; align-items:center; justify-content:center}
    .logos .logo{height:28px; opacity:.7; filter:grayscale(1)}

    /* Features */
    .section{padding:80px 0}
    .section h2{font-size:clamp(26px, 3.8vw, 36px); margin:0 0 12px}
    .section p.lead{color:var(--muted); max-width:760px}
    .features{display:grid; grid-template-columns:repeat(3, minmax(0,1fr)); gap:18px; margin-top:28px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03)); border:1px solid rgba(255,255,255,.08); border-radius:var(--radius); padding:22px; box-shadow:var(--shadow)}
    .card h3{margin:8px 0 6px; font-size:20px}
    .icon{width:44px; height:44px; border-radius:12px; display:grid; place-items:center; background:linear-gradient(135deg, rgba(110,231,255,.2), rgba(167,139,250,.2)); border:1px solid rgba(255,255,255,.12)}

    /* Showcase */
    .showcase{display:grid; grid-template-columns:1.1fr .9fr; gap:26px; align-items:center}
    .mock{border-radius:20px; border:1px solid rgba(255,255,255,.1); overflow:hidden; box-shadow:var(--shadow)}

    /* Testimonials */
    .testimonials{display:grid; grid-template-columns:repeat(3, minmax(0,1fr)); gap:18px; margin-top:28px}
    .quote{padding:20px; border-radius:18px; background:linear-gradient(180deg, rgba(255,255,255,.05), rgba(255,255,255,.02)); border:1px solid rgba(255,255,255,.08)}
    .quote b{display:block; margin-top:10px}

    /* Pricing */
    .pricing-grid{display:grid; grid-template-columns:repeat(3, minmax(0,1fr)); gap:18px; margin-top:28px}
    .price-card{position:relative}
    .price-card.popular{outline:2px solid var(--brand);}
    .ribbon{position:absolute; top:12px; right:-8px; rotate:2deg; background:linear-gradient(135deg, var(--brand), var(--brand-2)); color:#0a0a0a; font-weight:800; padding:6px 10px; border-radius:999px}
    .price{font-size:36px; font-weight:800}
    .toggle{display:inline-flex; gap:10px; align-items:center; background:rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.08); padding:6px; border-radius:999px}
    .toggle button{border:none; background:none; padding:8px 14px; border-radius:999px; color:var(--muted); cursor:pointer}
    .toggle button.active{background:linear-gradient(135deg, var(--brand), var(--brand-2)); color:#0a0a0a; font-weight:700}

    /* FAQ */
    .faq{max-width:900px; margin-inline:auto;}
    .faq-item{border:1px solid rgba(255,255,255,.08); border-radius:14px; margin-top:12px; background:rgba(255,255,255,.04)}
    .faq-q{display:flex; align-items:center; justify-content:space-between; gap:10px; padding:14px 16px; cursor:pointer}
    .faq-a{display:grid; grid-template-rows:0fr; transition:grid-template-rows .25s ease;}
    .faq-a.open{grid-template-rows:1fr}
    .faq-a .inner{overflow:hidden; padding:0 16px 14px; color:var(--muted)}

    /* Contact */
    form{display:grid; gap:12px; margin-top:16px}
    input, textarea{width:100%; padding:12px 14px; border-radius:12px; border:1px solid rgba(255,255,255,.1); background:rgba(255,255,255,.04); color:var(--text)}
    input:focus, textarea:focus{outline:none; box-shadow:var(--ring); border-color:color-mix(in oklab, var(--brand) 40%, #fff 0%/0.2)}
    .form-row{display:grid; grid-template-columns:1fr 1fr; gap:12px}
    .error{color:var(--danger); font-size:14px; display:none}
    .success{color:var(--accent); font-weight:700; display:none}

    /* Footer */
    footer{border-top:1px solid rgba(255,255,255,.08); padding:28px 0; color:var(--muted)}

    /* Utilities */
    .grid-2{display:grid; grid-template-columns:1fr 1fr; gap:24px}
    .muted{color:var(--muted)}
    .center{text-align:center}
    .stroke{border:1px solid rgba(255,255,255,.08); border-radius:var(--radius)}
    .hidden{display:none}

    /* Responsive */
    @media (max-width: 992px){
      .features, .testimonials, .pricing-grid{grid-template-columns:1fr 1fr}
      .showcase{grid-template-columns:1fr}
    }
    @media (max-width: 720px){
      nav ul{display:none}
      .hamburger{display:inline-grid; place-items:center}
      .metrics{grid-template-columns:1fr 1fr}
      .features, .testimonials, .pricing-grid{grid-template-columns:1fr}
      .form-row{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header aria-label="Primary">
    <div class="container nav">
      <a class="brand" href="#home" aria-label="Acme home">
        <span class="logo" aria-hidden="true"></span>
        <span>Acme Marketing</span>
      </a>
      <nav>
        <ul aria-label="Site navigation">
          <li><a href="#features">Features</a></li>
          <li><a href="#pricing">Pricing</a></li>
          <li><a href="#faq">FAQ</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <button class="hamburger" aria-label="Open menu" id="hamburger">☰</button>
      <div class="mobile-menu" id="mobileMenu" aria-hidden="true">
        <a href="#features">Features</a>
        <a href="#pricing">Pricing</a>
        <a href="#faq">FAQ</a>
        <a href="#contact">Contact</a>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero container" id="home">
    <span class="badge">✨ New: AI Campaigns 2.0</span>
    <h1>Turn clicks into customers with a landing page that actually sells.</h1>
    <p>Acme helps you plan, launch, and optimize campaigns in one place — with real‑time insights, built‑in A/B testing, and beautiful templates that convert.</p>
    <div class="cta">
      <a href="#pricing" class="btn btn-primary">Start Free Trial</a>
      <a href="#features" class="btn btn-ghost">See How It Works</a>
    </div>

    <div class="metrics">
      <div class="metric"><b>+38%</b><div class="muted">Avg. conversion lift</div></div>
      <div class="metric"><b>5 min</b><div class="muted">To publish a page</div></div>
      <div class="metric"><b>24/7</b><div class="muted">Priority support</div></div>
    </div>
  </section>

  <section class="logos container" aria-label="Trusted by">
    <div class="row">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/a/ab/Logo_TV_2022.svg" alt="TV" />
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/4/44/Microsoft_logo.svg" alt="Microsoft" />
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/2/2f/Google_2015_logo.svg" alt="Google" />
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/2/24/Adidas_logo.png" alt="Adidas" />
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/0/08/Netflix_2015_logo.svg" alt="Netflix" />
    </div>
  </section>

  <!-- Features -->
  <section class="section container" id="features">
    <h2>Everything you need to market smarter</h2>
    <p class="lead">Launch campaigns faster with built‑in analytics, AI content, and automated follow‑ups. No extra plugins. No glue code.</p>
    <div class="features">
      <article class="card reveal">
        <div class="icon" aria-hidden="true">📈</div>
        <h3>Analytics that make sense</h3>
        <p class="muted">See where visitors drop, what they click, and what drives revenue — not just traffic.</p>
      </article>
      <article class="card reveal">
        <div class="icon" aria-hidden="true">🧪</div>
        <h3>1‑click A/B tests</h3>
        <p class="muted">Test headlines, images, and CTAs. Ship the winner automatically when it’s clear.</p>
      </article>
      <article class="card reveal">
        <div class="icon" aria-hidden="true">🤖</div>
        <h3>AI copy & images</h3>
        <p class="muted">Generate on‑brand content and creative that matches your audience and offer.</p>
      </article>
      <article class="card reveal">
        <div class="icon" aria-hidden="true">🔗</div>
        <h3>Integrations</h3>
        <p class="muted">Connect your CRM, email, and ad platforms in minutes. Zero‑code required.</p>
      </article>
      <article class="card reveal">
        <div class="icon" aria-hidden="true">⚡</div>
        <h3>Blazing fast</h3>
        <p class="muted">Edge‑optimized delivery and image compression keep pages speedy worldwide.</p>
      </article>
      <article class="card reveal">
        <div class="icon" aria-hidden="true">🔒</div>
        <h3>Enterprise‑grade security</h3>
        <p class="muted">SSO, audit logs, and encrypted forms protect customer data by default.</p>
      </article>
    </div>
  </section>

  <!-- Showcase / Mockup -->
  <section class="section container">
    <div class="showcase">
      <div class="mock reveal">
        <img src="https://images.unsplash.com/photo-1556157382-97eda2d62296?q=80&w=1400&auto=format&fit=crop" alt="Dashboard mockup with charts"/>
      </div>
      <div>
        <h2>Campaigns in minutes, not weeks</h2>
        <p class="muted">Start with a template, tweak copy with AI, drag‑drop your sections, and publish. Our smart defaults help you avoid common conversion killers like weak hierarchy and clutter.</p>
        <ul>
          <li>✅ Landing pages, popups, bars</li>
          <li>✅ Forms with validation & spam shield</li>
          <li>✅ Real‑time events & cohorts</li>
        </ul>
        <a class="btn btn-primary" href="#pricing">Get Started</a>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="section container" aria-label="Testimonials">
    <h2>Loved by teams of all sizes</h2>
    <div class="testimonials" id="testimonials">
      <figure class="quote reveal">“We shipped our new funnel in a weekend and boosted signups by 42%.”<b>— Priya, Growth @ Zento</b></figure>
      <figure class="quote reveal">“The A/B testing is stupid simple. It paid for itself in a week.”<b>— Daniel, Founder @ Stackly</b></figure>
      <figure class="quote reveal">“Clean UI, great docs, fast support. Exactly what we needed.”<b>— Aisha, PM @ Finlytics</b></figure>
    </div>
  </section>

  <!-- Pricing -->
  <section class="section container" id="pricing">
    <div class="grid-2" style="align-items:center">
      <div>
        <h2>Simple pricing that scales</h2>
        <p class="muted">Switch between monthly and yearly. Cancel anytime in one click.</p>
      </div>
      <div class="center">
        <div class="toggle" role="tablist" aria-label="Billing toggle">
          <button id="billMonthly" class="active" aria-selected="true">Monthly</button>
          <button id="billYearly" aria-selected="false">Yearly <span class="badge" style="margin-left:6px">Save 20%</span></button>
        </div>
      </div>
    </div>

    <div class="pricing-grid">
      <div class="card price-card reveal">
        <h3>Starter</h3>
        <p class="muted">For personal projects</p>
        <div class="price"><span data-price="starter">₹150</span><span class="muted">/mo</span></div>
        <ul>
          <li>1 website</li>
          <li>Basic analytics</li>
          <li>Email support</li>
        </ul>
        <a class="btn btn-ghost" href="#">Choose Starter</a>
      </div>

      <div class="card price-card popular reveal">
        <span class="ribbon">Popular</span>
        <h3>Growth</h3>
        <p class="muted">For scaling teams</p>
        <div class="price"><span data-price="growth">₹350</span><span class="muted">/mo</span></div>
        <ul>
          <li>5 websites</li>
          <li>Full analytics & A/B</li>
          <li>Priority support</li>
        </ul>
        <a class="btn btn-primary" href="#">Choose Growth</a>
      </div>

      <div class="card price-card reveal">
        <h3>Enterprise</h3>
        <p class="muted">Custom needs & SSO</p>
        <div class="price"><span data-price="enterprise">₹999</span><span class="muted">/mo</span></div>
        <ul>
          <li>Unlimited websites</li>
          <li>Security & SSO</li>
          <li>Dedicated CSM</li>
        </ul>
        <a class="btn btn-ghost" href="#">Contact Sales</a>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section class="section container" id="faq">
    <h2>Frequently asked questions</h2>
    <div class="faq">
      <div class="faq-item reveal">
        <div class="faq-q" role="button" aria-expanded="false">How does the free trial work? <span>＋</span></div>
        <div class="faq-a"><div class="inner">Your trial includes all features for 14 days with no credit card. Keep your work if you upgrade.</div></div>
      </div>
      <div class="faq-item reveal">
        <div class="faq-q" role="button" aria-expanded="false">Can I cancel anytime? <span>＋</span></div>
        <div class="faq-a"><div class="inner">Yes, cancel in one click from your billing page. No hidden fees.</div></div>
      </div>
      <div class="faq-item reveal">
        <div class="faq-q" role="button" aria-expanded="false">Do you offer discounts for students/non‑profits? <span>＋</span></div>
        <div class="faq-a"><div class="inner">We offer 30% off for verified students, educators, and non‑profits.</div></div>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section class="section container" id="contact">
    <div class="grid-2">
      <div>
        <h2>Let’s talk</h2>
        <p class="muted">Questions, demos, or partnerships — drop us a message and we’ll reply within 24 hours.</p>
        <div id="formSuccess" class="success">Thanks! Your message has been sent.</div>
        <form id="contactForm" novalidate>
          <div class="form-row">
            <div>
              <label for="name">Name</label>
              <input id="name" name="name" placeholder="Your name" required>
              <div class="error" id="errName">Please enter your name</div>
            </div>
            <div>
              <label for="email">Email</label>
              <input id="email" name="email" type="email" placeholder="you@example.com" required>
              <div class="error" id="errEmail">Please enter a valid email</div>
            </div>
          </div>
          <div>
            <label for="message">Message</label>
            <textarea id="message" name="message" rows="5" placeholder="Tell us a little about your project" required></textarea>
            <div class="error" id="errMsg">Please enter a message</div>
          </div>
          <button class="btn btn-primary" type="submit">Send Message</button>
        </form>
      </div>
      <div class="card">
        <h3>Why teams choose Acme</h3>
        <ul>
          <li>⚡ Launch faster than your competition</li>
          <li>🎯 Built‑in insights to grow smarter</li>
          <li>🛡️ Security that passes enterprise audits</li>
          <li>🤝 Human support, not chatbots</li>
        </ul>
        <hr class="stroke"/>

      </div>
    </div>
  </section>

  <footer>
    <div class="container" style="display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:10px">
      <div>© <span id="year"></span> Acme Marketing. All rights reserved.</div>
      <div class="muted">Made with ❤️ for the web.</div>
    </div>
  </footer>

  <script>
    // Sticky: Mobile menu toggle
    const hamburger = document.getElementById('hamburger');
    const mobileMenu = document.getElementById('mobileMenu');
    hamburger?.addEventListener('click', () => {
      const open = mobileMenu.style.display === 'block';
      mobileMenu.style.display = open ? 'none' : 'block';
      mobileMenu.setAttribute('aria-hidden', String(open));
    });

    // Smooth scroll for anchor links
    document.querySelectorAll('a[href^="#"]').forEach(a => {
      a.addEventListener('click', (e) => {
        const id = a.getAttribute('href');
        if (!id || id === '#') return;
        const el = document.querySelector(id);
        if (el){ e.preventDefault(); el.scrollIntoView({behavior:'smooth', block:'start'}); }
        // Close mobile menu after click
        if (mobileMenu) mobileMenu.style.display = 'none';
      });
    });

    // Intersection reveal animations
    const revealEls = document.querySelectorAll('.reveal');
    const io = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting){
          entry.target.animate([
            {opacity:0, transform:'translateY(16px)'},
            {opacity:1, transform:'translateY(0)'}
          ], {duration:500, easing:'cubic-bezier(.2,.8,.2,1)', fill:'both'});
          io.unobserve(entry.target);
        }
      });
    }, {threshold:.12});
    revealEls.forEach(el => io.observe(el));

    // Pricing toggle
    const monthly = { starter:150, growth:350, enterprise:999 };
    const yearly  = { starter:1200, growth:3150, enterprise:5999 }; // per month billed yearly
    const priceSpans = {
      starter: document.querySelector('[data-price="starter"]'),
      growth: document.querySelector('[data-price="growth"]'),
      enterprise: document.querySelector('[data-price="enterprise"]')
    };
    function setBilling(mode){
      const m = mode === 'yearly' ? yearly : monthly;
      Object.keys(m).forEach(k => { if (priceSpans[k]) priceSpans[k].textContent = '₹' + m[k]; });
      document.getElementById('billMonthly').classList.toggle('active', mode==='monthly');
      document.getElementById('billYearly').classList.toggle('active', mode==='yearly');
      document.querySelectorAll('.price-card .muted').forEach((el) => {
        if (el.textContent.includes('/mo')) el.innerHTML = '/mo';
      });
    }
    document.getElementById('billMonthly').addEventListener('click',()=>setBilling('monthly'));
    document.getElementById('billYearly').addEventListener('click',()=>setBilling('yearly'));

    // FAQ accordion
    document.querySelectorAll('.faq-item').forEach(item => {
      const q = item.querySelector('.faq-q');
      const a = item.querySelector('.faq-a');
      q.addEventListener('click', () => {
        const open = a.classList.toggle('open');
        q.setAttribute('aria-expanded', String(open));
      });
    });

    // Contact form validation (client-side demo)
    const form = document.getElementById('contactForm');
    const errName = document.getElementById('errName');
    const errEmail = document.getElementById('errEmail');
    const errMsg = document.getElementById('errMsg');
    const success = document.getElementById('formSuccess');

    function isEmail(v){ return /^[^\s@]+@[^\s@]+\.[^\s@]+₹/.test(String(v).toLowerCase()); }

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      const name = form.name.value.trim();
      const email = form.email.value.trim();
      const message = form.message.value.trim();

      let valid = true;
      errName.style.display = name ? 'none' : 'block';
      if (!name) valid = false;

      const okEmail = isEmail(email);
      errEmail.style.display = okEmail ? 'none' : 'block';
      if (!okEmail) valid = false;

      errMsg.style.display = message ? 'none' : 'block';
      if (!message) valid = false;

      if (!valid) return;

      // Simulate send
      success.style.display = 'block';
      form.reset();
      setTimeout(()=> success.style.display='none', 4000);
    });

    // Footer year
    document.getElementById('year').textContent = new Date().getFullYear();

    // Accessibility: focus style for keyboard users
    document.addEventListener('keydown', (e)=>{
      if (e.key === 'Tab'){
        document.body.classList.add('show-focus');
      }
    });
  </script>
</body>
</html>
