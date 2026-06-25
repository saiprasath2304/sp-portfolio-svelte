<script lang="ts">
  import { onMount } from 'svelte';

  let cursorVisible = true;
  let navScrolled = false;
  let activeSection = 'hero';
  let spotifyConnected = false;
  let spotifyPlayer: any = null;
  let nowPlaying: { name: string; artist: string; albumArt: string; isPlaying: boolean } | null = null;
  let spotifyToken = '';
  let playerExpanded = false;

  const sections = ['about', 'experience', 'projects', 'skills', 'publications', 'contact'];

  onMount(() => {
    // Cursor blink
    const blink = setInterval(() => { cursorVisible = !cursorVisible; }, 530);

    // Nav scroll
    const onScroll = () => {
      navScrolled = window.scrollY > 40;
      const scrollY = window.scrollY + 120;
      for (const id of sections) {
        const el = document.getElementById(id);
        if (el && el.offsetTop <= scrollY) activeSection = id;
      }
    };
    window.addEventListener('scroll', onScroll, { passive: true });

    // Intersection observer for fade-in
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
    }, { threshold: 0.1 });
    document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

    return () => {
      clearInterval(blink);
      window.removeEventListener('scroll', onScroll);
      observer.disconnect();
    };
  });

  function scrollTo(id: string) {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
  }

  // Spotify OAuth
  function connectSpotify() {
    const clientId = 'YOUR_SPOTIFY_CLIENT_ID';
    const redirect = encodeURIComponent(window.location.origin + '/callback');
    const scopes = encodeURIComponent('streaming user-read-email user-read-private user-modify-playback-state user-read-playback-state');
    window.location.href = `https://accounts.spotify.com/authorize?client_id=${clientId}&response_type=token&redirect_uri=${redirect}&scope=${scopes}`;
  }

  function togglePlayerExpanded() { playerExpanded = !playerExpanded; }
</script>

<!-- NAV -->
<nav class:scrolled={navScrolled}>
  <div class="nav-inner">
    <span class="logo">sb<span class="accent">.</span></span>
    <div class="nav-links">
      {#each sections as s}
        <button class:active={activeSection === s} on:click={() => scrollTo(s)}>{s}</button>
      {/each}
    </div>
    <a href="/saiprasath_resume.pdf" download class="resume-btn">Resume ↓</a>
  </div>
</nav>

<!-- HERO -->
<section id="hero" class="hero">
  <div class="container">
    <p class="eyebrow">Full-Stack Developer & Data Engineer</p>
    <h1>
      Saiprasath B<span class="cursor" class:hidden={!cursorVisible}>_</span>
    </h1>
    <p class="hero-sub">
      Building production systems at the intersection of backend engineering,
      mobile development, and data infrastructure. Based in Chennai.
    </p>
    <div class="hero-cta">
      <button class="btn-primary" on:click={() => scrollTo('projects')}>View work</button>
      <button class="btn-ghost" on:click={() => scrollTo('contact')}>Get in touch</button>
    </div>
    <div class="hero-tags">
      {#each ['Node.js', 'Django', 'React Native', 'Flutter', 'PostgreSQL', 'Docker', 'dbt', 'Qdrant'] as t}
        <span class="tag">{t}</span>
      {/each}
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ABOUT -->
<section id="about" class="section fade-in">
  <div class="container two-col">
    <div class="section-label">About</div>
    <div class="section-content">
      <p>
        I'm a full-stack developer and data engineer with 2+ years of production experience,
        currently at <strong>Anjane Technologies</strong> in Chennai. I build things end-to-end —
        from database schema to mobile UI — with a strong focus on correctness, security, and
        systems that don't break under load.
      </p>
      <p>
        My work spans backend APIs in Node.js and Django, mobile apps in React Native and Flutter,
        data pipelines with dbt and Airbyte, and DevOps across Docker and Kubernetes. I'm
        particularly interested in authentication systems, financial-grade security, and
        vector-search infrastructure.
      </p>
      <p>
        Outside code: embedded systems (ESP32), Blender, and graphic design.
      </p>
      <div class="links-row">
        <a href="https://github.com/saiprasath2304" target="_blank" rel="noopener">GitHub ↗</a>
        <a href="https://linkedin.com/in/saiprasath23" target="_blank" rel="noopener">LinkedIn ↗</a>
        <a href="https://medium.com/@sp.pers23" target="_blank" rel="noopener">Medium ↗</a>
        <a href="mailto:sp.pers23@gmail.com">Email ↗</a>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- EXPERIENCE -->
<section id="experience" class="section fade-in">
  <div class="container two-col">
    <div class="section-label">Experience</div>
    <div class="section-content">
      <div class="exp-item">
        <div class="exp-header">
          <div>
            <h3>Software Engineer</h3>
            <p class="exp-company">Anjane Technologies</p>
          </div>
          <span class="exp-date">Nov 2023 — Present</span>
        </div>
        <ul class="exp-list">
          <li>Led backend and full-stack feature development using Django, Node.js, and PostgreSQL — delivered 8+ production features across 3+ internal teams</li>
          <li>Containerized and deployed 6+ services with Docker and Kubernetes, configured Nginx for production traffic</li>
          <li>Built SSO integration (Django-allauth) with Google, GitHub, Microsoft, and Snowflake OAuth</li>
          <li>Implemented CI/CD pipelines, RBAC user management, feature flag logic, and Slack webhook notifications</li>
          <li>Built and tested data workflows using dbt; integrated Airbyte for external data ingestion</li>
          <li>Contributed to internal tooling in Java and Spring Boot for data validations and logging workflows</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- PROJECTS -->
<section id="projects" class="section fade-in">
  <div class="container two-col">
    <div class="section-label">Projects</div>
    <div class="section-content">

      <div class="project-item">
        <div class="project-header">
          <h3>Perkspe</h3>
          <div class="project-links">
            <a href="https://perkspe.com" target="_blank" rel="noopener">perkspe.com ↗</a>
          </div>
        </div>
        <p class="project-desc">Reward redemption platform with VKYC, digital card issuance, and secure payments. Built the full stack — React Native frontend, Node.js/Express backend, PostgreSQL with Sequelize ORM.</p>
        <p class="project-detail">Integrated Transcorp Enterprise for KYC/card lifecycle, Syntizen for video KYC, and PayU for payments. Implemented platform-wide RBAC with hierarchical permissions, JWT auth, BullMQ/Redis job queues, and FCM push notifications with encrypted token storage.</p>
        <div class="tech-row">
          {#each ['React Native', 'Flutter', 'Node.js', 'PostgreSQL', 'BullMQ', 'Redis', 'FCM'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>DataOpsly</h3>
          <div class="project-links">
            <a href="https://dataopsly.com" target="_blank" rel="noopener">dataopsly.com ↗</a>
          </div>
        </div>
        <p class="project-desc">Self-managed dbt-Core services platform with SSO, Slack alerts, Airbyte triggers, and YAML-driven configuration management.</p>
        <p class="project-detail">Built comprehensive profile/permission systems, interactive UI with Tailwind CSS, and full test coverage with Playwright and Selenium. Delivered MkDocs product documentation.</p>
        <div class="tech-row">
          {#each ['Django', 'dbt', 'Airbyte', 'Snowflake', 'BetterAuth', 'Drizzle ORM', 'Playwright'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>FlowBoard</h3>
          <span class="wip">personal</span>
        </div>
        <p class="project-desc">Private SvelteKit-based kanban and project management tool with JSON file persistence, SSE-based real-time sync, and self-hosted VPS deployment.</p>
        <div class="tech-row">
          {#each ['SvelteKit', 'SSE', 'Node.js', 'Self-hosted'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>mini-jarvis / doc-bot</h3>
          <span class="wip">intern training</span>
        </div>
        <p class="project-desc">Multi-tenant RAG knowledge assistant and public documentation chatbot. Crawler, vector search with Qdrant, and an embeddable widget.</p>
        <p class="project-detail">Stack: SvelteKit, Drizzle ORM, Qdrant vector database, Xenova embeddings, Groq (llama-3.1-8b-instant) as LLM backend.</p>
        <div class="tech-row">
          {#each ['SvelteKit', 'Qdrant', 'RAG', 'Xenova', 'Groq', 'Playwright'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

      <div class="project-item">
        <div class="project-header">
          <h3>ESP32 Audio Player</h3>
          <span class="wip">hardware</span>
        </div>
        <p class="project-desc">Standalone iPod-style audio device built on ESP32 with MAX98357A I2S DAC, Bluetooth + wired audio, SPIFFS/SD card storage, OLED display, and physical controls. Roadmap to custom PCB and 3D-printed enclosure.</p>
        <div class="tech-row">
          {#each ['ESP32', 'Embedded C/C++', 'I2S', 'Bluetooth', 'KiCad'] as t}
            <span class="tech">{t}</span>
          {/each}
        </div>
      </div>

    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SKILLS -->
<section id="skills" class="section fade-in">
  <div class="container two-col">
    <div class="section-label">Skills</div>
    <div class="section-content skills-grid">

      <div class="skill-group">
        <h4>Languages & Frameworks</h4>
        <p>TypeScript, JavaScript, Python, Java, C/C++, Node.js, Express, Django, Next.js, React Native, Flutter, SvelteKit, SQL</p>
      </div>

      <div class="skill-group">
        <h4>Databases & ORMs</h4>
        <p>PostgreSQL, MySQL, MongoDB, Sequelize ORM, Drizzle ORM</p>
      </div>

      <div class="skill-group">
        <h4>Vector Search & AI</h4>
        <p>Qdrant, RAG pipelines, Xenova embeddings, Groq API, LLM integration, semantic search</p>
      </div>

      <div class="skill-group">
        <h4>Data & ETL</h4>
        <p>dbt, Airbyte, Snowflake, data pipeline design</p>
      </div>

      <div class="skill-group">
        <h4>DevOps & Infrastructure</h4>
        <p>Docker, Kubernetes, Nginx, CI/CD, AWS EC2, Vercel, self-hosted VPS</p>
      </div>

      <div class="skill-group">
        <h4>Auth & Security</h4>
        <p>Passport.js, BetterAuth, Django-allauth, JWT, RBAC, SSO (Google, GitHub, Microsoft, Snowflake OAuth)</p>
      </div>

      <div class="skill-group">
        <h4>Queues & Real-time</h4>
        <p>BullMQ, Redis, SSE, Socket.IO, Firebase/FCM</p>
      </div>

      <div class="skill-group">
        <h4>Testing & Tooling</h4>
        <p>Playwright, Selenium, Jest, Burp Suite, Frida, Charles Proxy, Postman</p>
      </div>

    </div>
  </div>
</section>

<div class="divider"></div>

<!-- EDUCATION -->
<section class="section fade-in">
  <div class="container two-col">
    <div class="section-label">Education</div>
    <div class="section-content">
      <div class="edu-item">
        <div class="exp-header">
          <div>
            <h3>MCA — Master of Computer Applications</h3>
            <p class="exp-company">SRM Institute of Science and Technology</p>
          </div>
          <span class="exp-date">Dec 2023 – Dec 2025</span>
        </div>
      </div>
      <div class="edu-item">
        <div class="exp-header">
          <div>
            <h3>BSc. Mathematics</h3>
            <p class="exp-company">Sri Sathya Sai Institute of Higher Learning</p>
          </div>
          <span class="exp-date">Jun 2019 – Aug 2023</span>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- PUBLICATIONS -->
<section id="publications" class="section fade-in">
  <div class="container two-col">
    <div class="section-label">Writing</div>
    <div class="section-content">
      <div class="pub-item">
        <a href="https://medium.com/django-unleashed/django-application-with-allauth-configuration-8df4d94e5a5d" target="_blank" rel="noopener">
          <h3>Django application with allauth configuration ↗</h3>
        </a>
        <p>Comprehensive guide to implementing Django allauth with OAuth providers.</p>
        <span class="pub-date">Jul 2024 · Medium</span>
      </div>
      <div class="pub-item">
        <a href="https://medium.com/snowflake/integrating-snowflake-oauth-with-django-a-step-by-step-guide-a70ab3312282" target="_blank" rel="noopener">
          <h3>Integrating Snowflake OAuth with Django ↗</h3>
        </a>
        <p>Step-by-step guide for Snowflake OAuth integration in Django applications.</p>
        <span class="pub-date">Aug 2024 · Medium</span>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTACT -->
<section id="contact" class="section fade-in">
  <div class="container">
    <div class="contact-block">
      <p class="eyebrow">Let's talk</p>
      <h2>Open to opportunities</h2>
      <p class="contact-sub">I'm always interested in interesting problems — whether that's a job, freelance project, or just a good conversation about systems design.</p>
      <a href="mailto:sp.pers23@gmail.com" class="btn-primary">sp.pers23@gmail.com</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container footer-inner">
    <span>© 2025 Saiprasath B</span>
    <div class="footer-links">
      <a href="https://github.com/saiprasath2304" target="_blank" rel="noopener">GitHub</a>
      <a href="https://linkedin.com/in/saiprasath23" target="_blank" rel="noopener">LinkedIn</a>
      <a href="https://medium.com/@sp.pers23" target="_blank" rel="noopener">Medium</a>
    </div>
  </div>
</footer>

<!-- SPOTIFY WIDGET -->
<div class="spotify-widget" class:expanded={playerExpanded}>
  {#if !spotifyConnected}
    <button class="spotify-connect" on:click={connectSpotify}>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
      <span>Connect Spotify</span>
    </button>
  {:else if nowPlaying}
    <button class="spotify-toggle" on:click={togglePlayerExpanded}>
      <img src={nowPlaying.albumArt} alt="album" class="album-thumb" />
      <div class="track-info">
        <span class="track-name">{nowPlaying.name}</span>
        <span class="track-artist">{nowPlaying.artist}</span>
      </div>
      <div class="spotify-icon">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="#1DB954"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
      </div>
    </button>
  {:else}
    <div class="spotify-idle">
      <svg width="14" height="14" viewBox="0 0 24 24" fill="#1DB954"><path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/></svg>
      <span>Nothing playing</span>
    </div>
  {/if}
</div>

<style>
/* NAV */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  padding: 0 2rem;
  transition: background 0.3s, border-bottom 0.3s;
}
nav.scrolled {
  background: rgba(10,10,15,0.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-inner {
  max-width: 1000px; margin: 0 auto;
  height: 60px; display: flex; align-items: center; gap: 2rem;
}
.logo { font-family: var(--font-display); font-size: 1.2rem; font-weight: 700; color: var(--text); }
.accent { color: var(--accent); }
.nav-links { display: flex; gap: 0.25rem; margin-left: auto; }
.nav-links button {
  background: none; border: none; cursor: pointer;
  color: var(--text-muted); font-family: var(--font-body); font-size: 0.8rem;
  padding: 0.4rem 0.75rem; border-radius: 4px; text-transform: uppercase; letter-spacing: 0.08em;
  transition: color 0.2s, background 0.2s;
}
.nav-links button:hover, .nav-links button.active { color: var(--text); background: var(--bg-hover); }
.resume-btn {
  font-family: var(--font-body); font-size: 0.8rem; font-weight: 500;
  color: var(--text-muted); border: 1px solid var(--border);
  padding: 0.35rem 0.9rem; border-radius: 4px;
  transition: color 0.2s, border-color 0.2s;
}
.resume-btn:hover { color: var(--text); border-color: var(--border-hover); }

/* LAYOUT */
.container { max-width: 1000px; margin: 0 auto; padding: 0 2rem; }
.two-col { display: grid; grid-template-columns: 140px 1fr; gap: 3rem; align-items: start; }
.section { padding: 5rem 0; }
.divider { max-width: 1000px; margin: 0 auto; height: 1px; background: var(--border); }

.section-label {
  font-family: var(--font-body); font-size: 0.72rem; font-weight: 500;
  text-transform: uppercase; letter-spacing: 0.12em; color: var(--text-dim);
  padding-top: 0.35rem;
}
.section-content { display: flex; flex-direction: column; gap: 2rem; }

/* FADE IN */
.fade-in { opacity: 0; transform: translateY(16px); transition: opacity 0.6s ease, transform 0.6s ease; }
.fade-in.visible { opacity: 1; transform: none; }

/* HERO */
.hero {
  min-height: 100vh; display: flex; align-items: center;
  padding-top: 60px;
}
.eyebrow {
  font-size: 0.78rem; text-transform: uppercase; letter-spacing: 0.14em;
  color: var(--accent-light); margin-bottom: 1.25rem; font-weight: 500;
}
.hero h1 {
  font-family: var(--font-display); font-size: clamp(3rem, 7vw, 5.5rem);
  font-weight: 700; line-height: 1.05; letter-spacing: -0.02em;
  color: var(--text); margin-bottom: 1.5rem;
}
.cursor { color: var(--accent); transition: opacity 0.1s; }
.cursor.hidden { opacity: 0; }
.hero-sub {
  max-width: 540px; color: var(--text-muted); font-size: 1.05rem; line-height: 1.75;
  margin-bottom: 2.5rem;
}
.hero-cta { display: flex; gap: 1rem; margin-bottom: 3rem; }
.btn-primary {
  background: var(--accent); color: #fff; border: none; cursor: pointer;
  font-family: var(--font-body); font-size: 0.875rem; font-weight: 500;
  padding: 0.7rem 1.5rem; border-radius: 5px; transition: background 0.2s, transform 0.15s;
}
.btn-primary:hover { background: var(--accent-light); transform: translateY(-1px); }
.btn-ghost {
  background: none; color: var(--text-muted); border: 1px solid var(--border); cursor: pointer;
  font-family: var(--font-body); font-size: 0.875rem;
  padding: 0.7rem 1.5rem; border-radius: 5px; transition: color 0.2s, border-color 0.2s;
}
.btn-ghost:hover { color: var(--text); border-color: var(--border-hover); }
.hero-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; }
.tag {
  font-size: 0.72rem; color: var(--text-dim); border: 1px solid var(--border);
  padding: 0.25rem 0.6rem; border-radius: 3px; letter-spacing: 0.04em;
}

/* EXPERIENCE */
.exp-item { display: flex; flex-direction: column; gap: 1rem; }
.exp-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 1rem; }
.exp-header h3 { font-family: var(--font-display); font-size: 1rem; font-weight: 600; color: var(--text); }
.exp-company { color: var(--text-muted); font-size: 0.875rem; margin-top: 0.2rem; }
.exp-date { font-size: 0.75rem; color: var(--text-dim); white-space: nowrap; }
.exp-list { list-style: none; display: flex; flex-direction: column; gap: 0.5rem; }
.exp-list li { color: var(--text-muted); font-size: 0.9rem; padding-left: 1rem; position: relative; }
.exp-list li::before { content: '—'; position: absolute; left: 0; color: var(--text-dim); }

/* PROJECTS */
.project-item {
  padding-bottom: 2rem; border-bottom: 1px solid var(--border);
  display: flex; flex-direction: column; gap: 0.75rem;
}
.project-item:last-child { border-bottom: none; padding-bottom: 0; }
.project-header { display: flex; align-items: baseline; gap: 1rem; }
.project-header h3 { font-family: var(--font-display); font-size: 1.05rem; font-weight: 600; color: var(--text); }
.project-links { margin-left: auto; }
.project-links a, .pub-item a h3 { font-size: 0.8rem; color: var(--accent-light); }
.project-desc { color: var(--text); font-size: 0.9rem; }
.project-detail { color: var(--text-muted); font-size: 0.875rem; }
.wip { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-dim); border: 1px solid var(--border); padding: 0.15rem 0.45rem; border-radius: 3px; }
.tech-row { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 0.25rem; }
.tech { font-size: 0.7rem; color: var(--text-dim); background: var(--bg-card); border: 1px solid var(--border); padding: 0.2rem 0.55rem; border-radius: 3px; }

/* SKILLS */
.skills-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.75rem; }
.skill-group h4 { font-family: var(--font-display); font-size: 0.78rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.08em; color: var(--text); margin-bottom: 0.4rem; }
.skill-group p { color: var(--text-muted); font-size: 0.875rem; }

/* EDUCATION */
.edu-item { padding-bottom: 1.5rem; }
.edu-item:last-child { padding-bottom: 0; }

/* PUBLICATIONS */
.pub-item { display: flex; flex-direction: column; gap: 0.4rem; padding-bottom: 1.75rem; border-bottom: 1px solid var(--border); }
.pub-item:last-child { border-bottom: none; }
.pub-item h3 { font-family: var(--font-display); font-size: 0.95rem; font-weight: 500; color: var(--accent-light); transition: color 0.2s; }
.pub-item a:hover h3 { color: var(--text); }
.pub-item p { color: var(--text-muted); font-size: 0.875rem; }
.pub-date { font-size: 0.75rem; color: var(--text-dim); }

/* CONTACT */
.contact-block { max-width: 520px; padding: 5rem 0; }
.contact-block h2 { font-family: var(--font-display); font-size: 2.5rem; font-weight: 700; margin-bottom: 1rem; }
.contact-sub { color: var(--text-muted); margin-bottom: 2rem; }

/* LINKS ROW */
.links-row { display: flex; gap: 1.5rem; flex-wrap: wrap; }
.links-row a { font-size: 0.875rem; color: var(--text-muted); transition: color 0.2s; }
.links-row a:hover { color: var(--text); }

/* FOOTER */
footer { border-top: 1px solid var(--border); padding: 2rem 0; }
.footer-inner { display: flex; justify-content: space-between; align-items: center; }
footer span { font-size: 0.8rem; color: var(--text-dim); }
.footer-links { display: flex; gap: 1.5rem; }
.footer-links a { font-size: 0.8rem; color: var(--text-dim); transition: color 0.2s; }
.footer-links a:hover { color: var(--text); }

/* SPOTIFY WIDGET */
.spotify-widget {
  position: fixed; bottom: 1.5rem; right: 1.5rem; z-index: 200;
  background: rgba(16, 16, 24, 0.95); backdrop-filter: blur(16px);
  border: 1px solid var(--border-hover); border-radius: 8px;
  overflow: hidden; transition: all 0.3s ease;
}
.spotify-connect, .spotify-toggle, .spotify-idle {
  display: flex; align-items: center; gap: 0.75rem;
  padding: 0.75rem 1rem; background: none; border: none; cursor: pointer;
  color: var(--text-muted); font-family: var(--font-body); font-size: 0.8rem;
  white-space: nowrap;
}
.spotify-connect:hover { color: var(--text); }
.album-thumb { width: 32px; height: 32px; border-radius: 3px; object-fit: cover; }
.track-info { display: flex; flex-direction: column; gap: 0.1rem; text-align: left; }
.track-name { color: var(--text); font-size: 0.8rem; font-weight: 500; }
.track-artist { color: var(--text-dim); font-size: 0.72rem; }
.spotify-idle { cursor: default; }

/* RESPONSIVE */
@media (max-width: 700px) {
  .two-col { grid-template-columns: 1fr; gap: 1.5rem; }
  .section-label { font-size: 0.65rem; }
  .skills-grid { grid-template-columns: 1fr; }
  .nav-links { display: none; }
  .exp-header { flex-direction: column; gap: 0.25rem; }
}
</style>
