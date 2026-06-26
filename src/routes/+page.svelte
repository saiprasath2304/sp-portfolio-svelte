<script lang="ts">
  import { onMount } from 'svelte';
  import { PUBLIC_SPOTIFY_CLIENT_ID } from '$env/static/public';

  let cursorVisible = $state(true);
  let navScrolled = $state(false);
  let activeSection = $state('hero');
  let playerExpanded = $state(false);

  // Spotify playlist embed — no login needed for visitors
  // Change this to any public Spotify playlist/album URI
  const SPOTIFY_PLAYLIST_URI = 'spotify:playlist:37i9dQZF1DX4sWSpwq3LiO'; // Lo-fi beats
  const SPOTIFY_EMBED_URL = `https://open.spotify.com/embed/playlist/37i9dQZF1DX4sWSpwq3LiO?utm_source=generator&theme=0`;

  const sections = ['about', 'experience', 'projects', 'skills', 'publications', 'contact'];

  onMount(() => {
    // ── Security: block right-click and devtools shortcuts ──────────────────
    const blockContextMenu = (e: MouseEvent) => e.preventDefault();

    const blockKeys = (e: KeyboardEvent) => {
      // Only block when THIS tab is focused
      if (document.hidden) return;
      const k = e.key.toLowerCase();
      // F12
      if (k === 'f12') { e.preventDefault(); return; }
      // Ctrl/Cmd + Shift + I / J / C (DevTools panels)
      if ((e.ctrlKey || e.metaKey) && e.shiftKey && ['i','j','c'].includes(k)) {
        e.preventDefault(); return;
      }
      // Ctrl/Cmd + U (view source)
      if ((e.ctrlKey || e.metaKey) && k === 'u') {
        e.preventDefault(); return;
      }
      // Ctrl/Cmd + S (save page)
      if ((e.ctrlKey || e.metaKey) && k === 's') {
        e.preventDefault(); return;
      }
    };

    document.addEventListener('contextmenu', blockContextMenu);
    document.addEventListener('keydown', blockKeys);

    // ── Cursor blink ────────────────────────────────────────────────────────
    const blink = setInterval(() => { cursorVisible = !cursorVisible; }, 530);

    // ── Nav + active section on scroll ──────────────────────────────────────
    const onScroll = () => {
      navScrolled = window.scrollY > 40;
      const scrollY = window.scrollY + 140;
      for (const id of sections) {
        const el = document.getElementById(id);
        if (el && el.offsetTop <= scrollY) activeSection = id;
      }
    };
    window.addEventListener('scroll', onScroll, { passive: true });

    return () => {
      document.removeEventListener('contextmenu', blockContextMenu);
      document.removeEventListener('keydown', blockKeys);
      clearInterval(blink);
      window.removeEventListener('scroll', onScroll);
    };
  });

  function scrollTo(id: string) {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
  }
</script>

<!-- ══════════════════════ NAV ══════════════════════ -->
<nav class:scrolled={navScrolled}>
  <div class="nav-inner">
    <button class="logo" onclick={() => scrollTo('hero')}>sb<span class="dot">.</span></button>
    <div class="nav-links">
      {#each sections as s}
        <button class:active={activeSection === s} onclick={() => scrollTo(s)}>{s}</button>
      {/each}
    </div>
    <a href="/saiprasath_resume.pdf" download class="resume-btn">Resume ↓</a>
  </div>
</nav>

<!-- ══════════════════════ HERO ══════════════════════ -->
<section id="hero" class="hero">
  <div class="container">
    <p class="eyebrow">Full-Stack Developer &amp; Data Engineer</p>
    <h1>Saiprasath B<span class="cursor" class:hidden={!cursorVisible}>_</span></h1>
    <p class="hero-sub">
      Building production systems at the intersection of backend engineering,
      mobile development, and data infrastructure. Based in Chennai.
    </p>
    <div class="hero-cta">
      <button class="btn-primary" onclick={() => scrollTo('projects')}>View work</button>
      <button class="btn-ghost" onclick={() => scrollTo('contact')}>Get in touch</button>
    </div>
    <div class="hero-tags">
      {#each ['Node.js', 'Django', 'React Native', 'Flutter', 'PostgreSQL', 'Docker', 'dbt', 'Qdrant', 'SvelteKit'] as t}
        <span class="tag">{t}</span>
      {/each}
    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ ABOUT ══════════════════════ -->
<section id="about" class="section">
  <div class="container two-col">
    <div class="section-label">About</div>
    <div class="section-content">
      <p>
        I'm a full-stack developer and data engineer with 2+ years of production experience,
        currently at <strong>Anjane Technologies</strong> in Chennai. I build things end-to-end —
        from database schema to mobile UI — with a strong focus on correctness, security, and
        systems that hold up under real load.
      </p>
      <p>
        My work spans backend APIs in Node.js and Django, mobile apps in React Native and Flutter,
        SvelteKit frontends, data pipelines with dbt and Airbyte, and DevOps across Docker and
        Kubernetes. I'm particularly interested in authentication systems, financial-grade security,
        and vector-search infrastructure using Qdrant for RAG pipelines.
      </p>
      <p>
        Outside code: embedded systems (ESP32 audio player), Blender 3D, and graphic design.
      </p>
      <div class="links-row">
        <a href="https://github.com/saiprasath2304" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
        <a href="https://linkedin.com/in/saiprasath23" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>
        <a href="https://medium.com/@sp.pers23" target="_blank" rel="noopener noreferrer">Medium ↗</a>
        <a href="mailto:sp.pers23@gmail.com">Email ↗</a>
      </div>
    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ EXPERIENCE ══════════════════════ -->
<section id="experience" class="section">
  <div class="container two-col">
    <div class="section-label">Experience</div>
    <div class="section-content">
      <div class="exp-block">
        <div class="exp-header">
          <div>
            <h3>Software Engineer</h3>
            <p class="exp-company">Anjane Technologies · Chennai</p>
          </div>
          <span class="exp-date">Nov 2023 — Present</span>
        </div>
        <ul class="exp-list">
          <li>Led backend and full-stack feature development using Django, Node.js, and PostgreSQL — delivered 8+ production features across 3+ internal teams, reducing feature turnaround by ~20%</li>
          <li>Containerized and deployed 6+ services with Docker and Kubernetes; configured Nginx for production traffic routing</li>
          <li>Built SSO integration (Django-allauth) with Google, GitHub, Microsoft, and Snowflake OAuth providers</li>
          <li>Implemented CI/CD pipelines, RBAC user management, feature flag logic, and Slack webhook notifications</li>
          <li>Designed and tested data workflows using dbt; integrated Airbyte for external data ingestion pipelines</li>
          <li>Contributed to internal tooling in Java and Spring Boot for data validation and logging workflows</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ PROJECTS ══════════════════════ -->
<section id="projects" class="section">
  <div class="container two-col">
    <div class="section-label">Projects</div>
    <div class="section-content">

      <div class="project-item">
        <div class="project-header">
          <h3>Perkspe</h3>
          <div class="project-meta">
            <span class="badge live">In Progress</span>
            <a href="https://perkspe.com" target="_blank" rel="noopener noreferrer">perkspe.com ↗</a>
          </div>
        </div>
        <p class="project-desc">
          Fintech rewards and redemption platform with VKYC onboarding, digital card issuance, and
          secure payment processing. Built the complete stack — React Native and Flutter mobile apps,
          Node.js/Express backend, PostgreSQL with Sequelize ORM, and a React admin frontend with
          TanStack Router and AG Grid.
        </p>
        <p class="project-detail">
          Integrated Transcorp Enterprise for KYC and card lifecycle management, Syntizen for video
          KYC, and PayU for end-to-end payment processing. Platform-wide RBAC with hierarchical
          permissions, JWT auth, BullMQ/Redis job queues, FCM push notifications with encrypted
          token storage, and server-side rate limiting.
        </p>
        <div class="tech-row">
          {#each ['React Native', 'Flutter', 'Node.js', 'Express', 'PostgreSQL', 'BullMQ', 'Redis', 'FCM', 'JWT', 'Sequelize'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>DataOpsly</h3>
          <div class="project-meta">
            <a href="https://dataopsly.com" target="_blank" rel="noopener noreferrer">dataopsly.com ↗</a>
          </div>
        </div>
        <p class="project-desc">
          Self-managed dbt-Core services platform with multi-provider SSO, Slack alerts, Airbyte
          triggers, and YAML-driven configuration management. Built comprehensive profile and
          permission systems with interactive Tailwind UI.
        </p>
        <p class="project-detail">
          Full test coverage with Playwright and Selenium. Delivered MkDocs product documentation
          and demo videos via Loom.
        </p>
        <div class="tech-row">
          {#each ['Django', 'dbt', 'Airbyte', 'Snowflake', 'BetterAuth', 'Drizzle ORM', 'Playwright', 'Selenium', 'Nginx'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>mini-jarvis &amp; doc-bot</h3>
          <div class="project-meta">
            <span class="badge">RAG / Vector DB</span>
          </div>
        </div>
        <p class="project-desc">
          Multi-tenant RAG knowledge assistant and public documentation chatbot built as intern
          training projects. Playwright/Crawlee web crawler, Qdrant vector store, semantic search,
          and an embeddable vanilla JS widget with JWT-protected admin panel.
        </p>
        <p class="project-detail">
          Stack: SvelteKit, Drizzle ORM, Qdrant Cloud, Xenova embeddings (all-MiniLM-L6-v2),
          Groq llama-3.1-8b-instant. Deployed on Vercel + Neon + Qdrant Cloud.
        </p>
        <div class="tech-row">
          {#each ['SvelteKit', 'Qdrant', 'Xenova', 'Groq', 'Drizzle ORM', 'Playwright', 'Crawlee', 'Vercel', 'Neon'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>FlowBoard</h3>
          <div class="project-meta">
            <span class="badge">Personal</span>
          </div>
        </div>
        <p class="project-desc">
          Self-hosted SvelteKit kanban and project management tool with SSE-based real-time sync,
          JSON file persistence, and VPS deployment. Built to replace Trello for personal use.
        </p>
        <div class="tech-row">
          {#each ['SvelteKit', 'SSE', 'Node.js', 'Self-hosted'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>ESP32 Audio Player</h3>
          <div class="project-meta">
            <span class="badge">Hardware</span>
          </div>
        </div>
        <p class="project-desc">
          Standalone iPod-style audio device built on ESP32 with MAX98357A I2S DAC, Bluetooth
          audio, SD card storage, OLED display, and physical controls. Focused on low-power
          optimization and embedded firmware design.
        </p>
        <p class="project-detail">
          Roadmap: custom KiCad PCB design and 3D-printed enclosure.
        </p>
        <div class="tech-row">
          {#each ['ESP32', 'Embedded C/C++', 'I2S', 'Bluetooth', 'KiCad'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ SKILLS ══════════════════════ -->
<section id="skills" class="section">
  <div class="container two-col">
    <div class="section-label">Skills</div>
    <div class="section-content skills-wrap">

      <div class="skill-group">
        <h4>Languages &amp; Frameworks</h4>
        <p>TypeScript, JavaScript, Python, Java, C/C++, Node.js, Express, Django, SvelteKit, Next.js, React Native, Flutter, SQL</p>
      </div>

      <div class="skill-group">
        <h4>Databases &amp; ORMs</h4>
        <p>PostgreSQL, MySQL, MongoDB, Sequelize ORM, Drizzle ORM, Neon</p>
      </div>

      <div class="skill-group">
        <h4>Vector Search &amp; AI</h4>
        <p>Qdrant, RAG pipelines, Xenova embeddings, Groq API, LLM integration, semantic search, document chunking</p>
      </div>

      <div class="skill-group">
        <h4>Data &amp; ETL</h4>
        <p>dbt, Airbyte, Snowflake, data pipeline design and orchestration</p>
      </div>

      <div class="skill-group">
        <h4>DevOps &amp; Infrastructure</h4>
        <p>Docker, Kubernetes, Nginx, CI/CD, AWS EC2, Vercel, self-hosted VPS, systemd</p>
      </div>

      <div class="skill-group">
        <h4>Auth &amp; Security</h4>
        <p>Passport.js, BetterAuth, Django-allauth, JWT, RBAC, SSO — Google, GitHub, Microsoft, Snowflake OAuth</p>
      </div>

      <div class="skill-group">
        <h4>Queues &amp; Real-time</h4>
        <p>BullMQ, Redis, SSE, Socket.IO, Firebase Admin SDK, FCM push notifications</p>
      </div>

      <div class="skill-group">
        <h4>Testing &amp; Tooling</h4>
        <p>Playwright, Selenium, Jest, Burp Suite, Frida, Charles Proxy, Postman, MkDocs</p>
      </div>

    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ EDUCATION ══════════════════════ -->
<section class="section">
  <div class="container two-col">
    <div class="section-label">Education</div>
    <div class="section-content">
      <div class="edu-block">
        <div class="exp-header">
          <div>
            <h3>MCA — Master of Computer Applications</h3>
            <p class="exp-company">SRM Institute of Science and Technology</p>
          </div>
          <span class="exp-date">Dec 2023 – Dec 2025</span>
        </div>
        <p class="edu-note">Next.js · Drizzle ORM · Playwright · Jest</p>
      </div>
      <div class="edu-block">
        <div class="exp-header">
          <div>
            <h3>BSc. Mathematics</h3>
            <p class="exp-company">Sri Sathya Sai Institute of Higher Learning</p>
          </div>
          <span class="exp-date">Jun 2019 – Aug 2023</span>
        </div>
        <p class="edu-note">C · C++ · MongoDB · Blender</p>
      </div>
    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ PUBLICATIONS ══════════════════════ -->
<section id="publications" class="section">
  <div class="container two-col">
    <div class="section-label">Writing</div>
    <div class="section-content">
      <a class="pub-item" href="https://medium.com/django-unleashed/django-application-with-allauth-configuration-8df4d94e5a5d" target="_blank" rel="noopener noreferrer">
        <div class="pub-header">
          <h3>Django application with allauth configuration</h3>
          <span class="pub-date">Jul 2024 · Medium ↗</span>
        </div>
        <p>Comprehensive guide to implementing Django allauth with multiple OAuth providers including Google, GitHub, and Microsoft.</p>
      </a>
      <a class="pub-item" href="https://medium.com/snowflake/integrating-snowflake-oauth-with-django-a-step-by-step-guide-a70ab3312282" target="_blank" rel="noopener noreferrer">
        <div class="pub-header">
          <h3>Integrating Snowflake OAuth with Django</h3>
          <span class="pub-date">Aug 2024 · Medium ↗</span>
        </div>
        <p>Step-by-step technical guide for Snowflake OAuth integration in Django applications, covering token management and session handling.</p>
      </a>
    </div>
  </div>
</section>

<hr class="divider" />

<!-- ══════════════════════ CONTACT ══════════════════════ -->
<section id="contact" class="section">
  <div class="container">
    <div class="contact-block">
      <p class="eyebrow">Get in touch</p>
      <h2>Open to opportunities</h2>
      <p class="contact-sub">
        I'm always interested in interesting problems — a full-time role, freelance project,
        or a good conversation about systems design.
      </p>
      <a href="mailto:sp.pers23@gmail.com" class="btn-primary contact-btn">sp.pers23@gmail.com</a>
    </div>
  </div>
</section>

<!-- ══════════════════════ FOOTER ══════════════════════ -->
<footer>
  <div class="container footer-inner">
    <span>© 2025 Saiprasath B</span>
    <div class="footer-links">
      <a href="https://github.com/saiprasath2304" target="_blank" rel="noopener noreferrer">GitHub</a>
      <a href="https://linkedin.com/in/saiprasath23" target="_blank" rel="noopener noreferrer">LinkedIn</a>
      <a href="https://medium.com/@sp.pers23" target="_blank" rel="noopener noreferrer">Medium</a>
    </div>
  </div>
</footer>

<!-- ══════════════════════ SPOTIFY PLAYER ══════════════════════ -->
<div class="spotify-bar" class:expanded={playerExpanded}>
  <button class="spotify-pill" onclick={() => playerExpanded = !playerExpanded} aria-label="Toggle music player">
    <svg class="spotify-logo" viewBox="0 0 24 24" fill="#1DB954" width="16" height="16">
      <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
    </svg>
    <span class="spotify-label">Music</span>
    <svg class="chevron" class:open={playerExpanded} viewBox="0 0 20 20" fill="currentColor" width="14" height="14">
      <path fill-rule="evenodd" d="M14.707 12.707a1 1 0 01-1.414 0L10 9.414l-3.293 3.293a1 1 0 01-1.414-1.414l4-4a1 1 0 011.414 0l4 4a1 1 0 010 1.414z" clip-rule="evenodd"/>
    </svg>
  </button>

  {#if playerExpanded}
    <div class="spotify-embed-wrap">
      <iframe
        src={SPOTIFY_EMBED_URL}
        width="100%"
        height="352"
        frameborder="0"
        allowfullscreen
        allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
        loading="lazy"
        title="Spotify Player"
      ></iframe>
    </div>
  {/if}
</div>

<style>
/* ── NAV ─────────────────────────────────────────────── */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  padding: 0 2rem;
  transition: background 0.3s, border-bottom 0.3s;
}
nav.scrolled {
  background: rgba(15,17,23,0.92);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border);
}
.nav-inner {
  max-width: 1060px; margin: 0 auto;
  height: 62px; display: flex; align-items: center; gap: 1.5rem;
}
.logo {
  font-family: var(--font-display); font-size: 1.15rem; font-weight: 700;
  color: var(--text); background: none; border: none; cursor: pointer;
  padding: 0; letter-spacing: -0.01em;
}
.dot { color: var(--accent); }
.nav-links { display: flex; gap: 0.125rem; margin-left: auto; }
.nav-links button {
  background: none; border: none; cursor: pointer;
  color: var(--text-muted); font-family: var(--font-body); font-size: 0.78rem;
  padding: 0.4rem 0.7rem; border-radius: 5px;
  text-transform: uppercase; letter-spacing: 0.07em;
  transition: color 0.2s, background 0.2s;
}
.nav-links button:hover { color: var(--text); background: var(--bg-hover); }
.nav-links button.active { color: var(--text); background: var(--bg-card); }
.resume-btn {
  font-family: var(--font-body); font-size: 0.78rem; font-weight: 500;
  color: var(--text-muted); border: 1px solid var(--border);
  padding: 0.35rem 0.85rem; border-radius: 5px;
  transition: color 0.2s, border-color 0.2s;
  flex-shrink: 0;
}
.resume-btn:hover { color: var(--text); border-color: var(--border-hover); }

/* ── LAYOUT ──────────────────────────────────────────── */
.container { max-width: 1060px; margin: 0 auto; padding: 0 2.5rem; }
.two-col {
  display: grid;
  grid-template-columns: 160px 1fr;
  gap: 4rem;
  align-items: start;
}
.section { padding: 5.5rem 0; }
hr.divider {
  max-width: 1060px; margin: 0 auto 0;
  border: none; border-top: 1px solid var(--border);
}
.section-label {
  font-family: var(--font-body); font-size: 0.7rem; font-weight: 500;
  text-transform: uppercase; letter-spacing: 0.13em; color: var(--text-dim);
  padding-top: 0.4rem; position: sticky; top: 80px;
}
.section-content { display: flex; flex-direction: column; gap: 2.25rem; }

/* ── HERO ────────────────────────────────────────────── */
.hero {
  min-height: 100vh; display: flex; align-items: center;
  padding-top: 62px;
}
.eyebrow {
  font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.16em;
  color: var(--accent-light); margin-bottom: 1.25rem; font-weight: 500;
}
h1 {
  font-family: var(--font-display);
  font-size: clamp(3rem, 7vw, 5.5rem);
  font-weight: 700; line-height: 1.04; letter-spacing: -0.025em;
  color: var(--text); margin-bottom: 1.5rem;
}
.cursor { color: var(--accent); }
.cursor.hidden { opacity: 0; }
.hero-sub {
  max-width: 520px; color: var(--text-muted);
  font-size: 1.05rem; line-height: 1.8; margin-bottom: 2.5rem;
}
.hero-cta { display: flex; gap: 0.75rem; margin-bottom: 3rem; flex-wrap: wrap; }
.btn-primary {
  background: var(--accent); color: #fff; border: none; cursor: pointer;
  font-family: var(--font-body); font-size: 0.875rem; font-weight: 500;
  padding: 0.65rem 1.4rem; border-radius: 6px;
  transition: background 0.2s, transform 0.15s;
  display: inline-block;
}
.btn-primary:hover { background: var(--accent-light); transform: translateY(-1px); }
.btn-ghost {
  background: none; color: var(--text-muted); cursor: pointer;
  border: 1px solid var(--border);
  font-family: var(--font-body); font-size: 0.875rem;
  padding: 0.65rem 1.4rem; border-radius: 6px;
  transition: color 0.2s, border-color 0.2s;
}
.btn-ghost:hover { color: var(--text); border-color: var(--border-hover); }
.hero-tags { display: flex; flex-wrap: wrap; gap: 0.45rem; }
.tag {
  font-size: 0.7rem; color: var(--text-dim);
  border: 1px solid var(--border);
  padding: 0.25rem 0.6rem; border-radius: 4px; letter-spacing: 0.03em;
  background: var(--bg-subtle);
}

/* ── EXPERIENCE ──────────────────────────────────────── */
.exp-block { display: flex; flex-direction: column; gap: 1.1rem; }
.exp-header {
  display: flex; justify-content: space-between;
  align-items: flex-start; gap: 1rem;
}
.exp-header h3 {
  font-family: var(--font-display); font-size: 1rem;
  font-weight: 600; color: var(--text);
}
.exp-company { color: var(--text-muted); font-size: 0.875rem; margin-top: 0.2rem; }
.exp-date { font-size: 0.75rem; color: var(--text-dim); white-space: nowrap; flex-shrink: 0; }
.exp-list { list-style: none; display: flex; flex-direction: column; gap: 0.6rem; }
.exp-list li {
  color: var(--text-muted); font-size: 0.9rem;
  padding-left: 1.25rem; position: relative; line-height: 1.65;
}
.exp-list li::before {
  content: '–'; position: absolute; left: 0;
  color: var(--text-dim);
}

/* ── PROJECTS ────────────────────────────────────────── */
.project-item {
  display: flex; flex-direction: column; gap: 0.8rem;
  padding-bottom: 2.5rem;
  border-bottom: 1px solid var(--border);
}
.project-item:last-child { border-bottom: none; padding-bottom: 0; }
.project-header {
  display: flex; align-items: flex-start;
  justify-content: space-between; gap: 1rem; flex-wrap: wrap;
}
.project-header h3 {
  font-family: var(--font-display); font-size: 1.05rem;
  font-weight: 600; color: var(--text);
}
.project-meta {
  display: flex; align-items: center; gap: 0.75rem; flex-shrink: 0;
}
.project-meta a { font-size: 0.78rem; color: var(--accent-light); }
.badge {
  font-size: 0.65rem; text-transform: uppercase; letter-spacing: 0.1em;
  color: var(--text-dim); border: 1px solid var(--border);
  padding: 0.15rem 0.5rem; border-radius: 3px;
  background: var(--bg-subtle);
}
.badge.live { color: #4ADE80; border-color: rgba(74,222,128,0.25); background: rgba(74,222,128,0.06); }
.project-desc { color: var(--text); font-size: 0.92rem; line-height: 1.7; }
.project-detail { color: var(--text-muted); font-size: 0.875rem; line-height: 1.7; }
.tech-row { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.tech {
  font-size: 0.68rem; color: var(--text-dim);
  background: var(--bg-card); border: 1px solid var(--border);
  padding: 0.2rem 0.55rem; border-radius: 3px; letter-spacing: 0.02em;
}

/* ── SKILLS ──────────────────────────────────────────── */
.skills-wrap {
  display: grid !important;
  grid-template-columns: 1fr 1fr;
  gap: 2rem !important;
}
.skill-group h4 {
  font-family: var(--font-display); font-size: 0.75rem; font-weight: 600;
  text-transform: uppercase; letter-spacing: 0.09em;
  color: var(--text); margin-bottom: 0.45rem;
}
.skill-group p { color: var(--text-muted); font-size: 0.875rem; line-height: 1.65; }

/* ── EDUCATION ───────────────────────────────────────── */
.edu-block { display: flex; flex-direction: column; gap: 0.5rem; }
.edu-note { font-size: 0.8rem; color: var(--text-dim); }

/* ── PUBLICATIONS ────────────────────────────────────── */
.pub-item {
  display: flex; flex-direction: column; gap: 0.5rem;
  padding-bottom: 2rem; border-bottom: 1px solid var(--border);
  text-decoration: none;
}
.pub-item:last-child { border-bottom: none; padding-bottom: 0; }
.pub-header { display: flex; justify-content: space-between; align-items: baseline; gap: 1rem; flex-wrap: wrap; }
.pub-item h3 {
  font-family: var(--font-display); font-size: 0.95rem; font-weight: 500;
  color: var(--text); transition: color 0.2s;
}
.pub-item:hover h3 { color: var(--accent-light); }
.pub-item p { color: var(--text-muted); font-size: 0.875rem; line-height: 1.65; }
.pub-date { font-size: 0.72rem; color: var(--text-dim); white-space: nowrap; flex-shrink: 0; }

/* ── CONTACT ─────────────────────────────────────────── */
.contact-block { max-width: 560px; padding: 4rem 0; }
.contact-block h2 {
  font-family: var(--font-display); font-size: clamp(2rem, 4vw, 2.8rem);
  font-weight: 700; letter-spacing: -0.02em; margin-bottom: 1rem;
}
.contact-sub { color: var(--text-muted); margin-bottom: 2rem; line-height: 1.75; }
.contact-btn { display: inline-block; }

/* ── LINKS ROW ───────────────────────────────────────── */
.links-row { display: flex; gap: 1.5rem; flex-wrap: wrap; }
.links-row a { font-size: 0.875rem; color: var(--text-muted); transition: color 0.2s; }
.links-row a:hover { color: var(--text); }

/* ── FOOTER ──────────────────────────────────────────── */
footer { border-top: 1px solid var(--border); padding: 2rem 0; }
.footer-inner { display: flex; justify-content: space-between; align-items: center; }
footer span { font-size: 0.8rem; color: var(--text-dim); }
.footer-links { display: flex; gap: 1.5rem; }
.footer-links a { font-size: 0.8rem; color: var(--text-dim); transition: color 0.2s; }
.footer-links a:hover { color: var(--text); }

/* ── SPOTIFY PLAYER ──────────────────────────────────── */
.spotify-bar {
  position: fixed; bottom: 1.5rem; right: 1.5rem; z-index: 200;
  width: 56px;
  background: rgba(22, 27, 39, 0.96);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid var(--border-hover);
  border-radius: 12px;
  overflow: hidden;
  transition: width 0.3s cubic-bezier(0.4,0,0.2,1), border-radius 0.3s;
  box-shadow: 0 8px 32px rgba(0,0,0,0.4);
}
.spotify-bar.expanded {
  width: 340px;
  border-radius: 12px;
}
.spotify-pill {
  display: flex; align-items: center; gap: 0.5rem;
  padding: 0.75rem;
  background: none; border: none; cursor: pointer;
  color: var(--text-muted); font-family: var(--font-body); font-size: 0.8rem;
  width: 100%; white-space: nowrap; overflow: hidden;
  transition: color 0.2s;
}
.spotify-pill:hover { color: var(--text); }
.spotify-logo { flex-shrink: 0; }
.spotify-label { flex: 1; font-weight: 500; overflow: hidden; }
.chevron { flex-shrink: 0; color: var(--text-dim); transition: transform 0.3s; }
.chevron.open { transform: rotate(180deg); }
.spotify-embed-wrap {
  border-top: 1px solid var(--border);
}
.spotify-embed-wrap iframe { display: block; border-radius: 0 0 12px 12px; }

/* ── RESPONSIVE ──────────────────────────────────────── */
@media (max-width: 720px) {
  .two-col { grid-template-columns: 1fr; gap: 1.25rem; }
  .section-label { position: static; }
  .skills-wrap { grid-template-columns: 1fr !important; }
  .nav-links { display: none; }
  .exp-header { flex-direction: column; gap: 0.3rem; }
  .pub-header { flex-direction: column; gap: 0.25rem; }
  .spotify-bar.expanded { width: calc(100vw - 3rem); }
}
</style>
