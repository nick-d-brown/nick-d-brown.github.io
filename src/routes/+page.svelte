<script>
  import Aurora from '$lib/components/Aurora.svelte';
  import NodeGraphBackground from '$lib/components/NodeGraphBackground.svelte';
  import GlassCard from '$lib/components/GlassCard.svelte';
  import GradientText from '$lib/components/GradientText.svelte';
  import WordRoll from '$lib/components/WordRoll.svelte';
  import StatCounter from '$lib/components/StatCounter.svelte';
  import EyebrowPill from '$lib/components/EyebrowPill.svelte';
  import FloatingSparkles from '$lib/components/FloatingSparkles.svelte';
  import LogoMarquee from '$lib/components/LogoMarquee.svelte';

  const heroBlobs = [
    { color: 'rgba(124,58,237,0.4)', x: 18, y: 28, size: 68 },
    { color: 'rgba(236,72,153,0.3)', x: 82, y: 22, size: 58 },
    { color: 'rgba(6,182,212,0.25)', x: 52, y: 82, size: 58 },
  ];

  const skills = [
    { kind: 'text', label: 'Angular' },
    { kind: 'text', label: 'TypeScript' },
    { kind: 'text', label: 'C# / ASP.NET' },
    { kind: 'text', label: 'MS SQL Server' },
    { kind: 'text', label: 'Azure DevOps' },
    { kind: 'text', label: 'Git' },
    { kind: 'text', label: 'HTML & CSS' },
    { kind: 'text', label: 'Webpack' },
    { kind: 'text', label: 'LESS' },
    { kind: 'text', label: 'Agile' },
    { kind: 'text', label: 'SvelteKit' },
    { kind: 'text', label: 'Node.js' },
  ];
</script>

<svelte:head>
  <title>Nick Brown — Software Engineer</title>
</svelte:head>

<!-- NAV -->
<nav class="nav">
  <a href="#top" class="nav-logo">
    <GradientText>NDB</GradientText>
  </a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="top" class="hero">
  <NodeGraphBackground density={55} baseOpacity={0.35} />
  <Aurora animated blobs={heroBlobs} />
  <FloatingSparkles count={14} />

  <div class="hero-content">
    <EyebrowPill>SE3 · Anglepoint · 5+ Years</EyebrowPill>

    <h1 class="hero-name">
      <GradientText>Nick Brown</GradientText>
    </h1>

    <p class="hero-role">
      <WordRoll
        words={['Software Engineer', 'Frontend Specialist', 'Full Stack Developer', 'Technical Lead']}
        gradient
        intervalMs={2500}
      />
    </p>

    <p class="hero-sub">
      Building enterprise software that ships, scales, and doesn't make you cry at 2am.
    </p>

    <div class="hero-actions">
      <a href="#experience" class="pui-btn pui-btn--glow pui-btn--lg">View My Work</a>
      <a
        href="https://github.com/nick-d-brown"
        target="_blank"
        rel="noopener noreferrer"
        class="pui-btn pui-btn--ghost pui-btn--lg"
      >GitHub</a>
    </div>
  </div>
</section>

<!-- STATS -->
<section class="stats-section">
  <div class="stats-grid">
    <div class="stat-item">
      <span class="stat-number">
        <StatCounter target={5} durationMs={1200} format={(n) => `${n}+`} />
      </span>
      <span class="stat-label">Years Engineering</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">
        <StatCounter target={33} durationMs={1500} format={(n) => `${n}%`} />
      </span>
      <span class="stat-label">User Growth Driven</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">2×</span>
      <span class="stat-label">Gartner Industry Leader</span>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about" class="section about-section">
  <EyebrowPill icon={false}>About</EyebrowPill>
  <h2 class="section-heading">A little about me</h2>
  <div class="about-text">
    <p>
      I'm a full stack engineer with 5+ years at <strong>Anglepoint</strong> — the kind of
      tenure that means I've been both the person who refactors the entire codebase and the
      person who defined what to build in the first place.
    </p>
    <p>
      I've moved from SE2 → Product Manager → SE3, which gives me a perspective most engineers
      don't have: I've sat in user interviews, written product specs, prioritized roadmaps
      against competing stakeholders, and then personally implemented the features.
    </p>
    <p>
      Formally educated in Environmental Studies &amp; Geography at the University of Utah —
      I approach systems thinking from a surprisingly nonlinear direction.
    </p>
    <p class="about-hobbies">
      Road biking · Mountain biking · Trail running · Paddle boarding · RV travels · Opinionated beer tasting
    </p>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="experience-outer">
  <div class="section experience-section">
    <EyebrowPill icon={false}>Experience</EyebrowPill>
    <h2 class="section-heading">Where I've been</h2>
    <div class="experience-grid">

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">⚡</div>
        <h3 class="pui-glass-card__title">Software Engineer 3</h3>
        <p class="card-period">Anglepoint · Nov 2022 – Present</p>
        <ul class="card-bullets">
          <li>Led major .NET solution migration as frontend subject matter expert</li>
          <li>Planned and shipped major features from design through deployment</li>
          <li>Conducted code reviews and mentored junior engineers</li>
          <li>Contributed to engineering hiring panel — interviews, resume reviews, selection</li>
        </ul>
      </GlassCard>

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">📈</div>
        <h3 class="pui-glass-card__title">Product Manager</h3>
        <p class="card-period">Anglepoint · Oct 2020 – Nov 2022</p>
        <ul class="card-bullets">
          <li>Grew monthly active users by 33%</li>
          <li>Led product to Gartner industry leader recognition 2 years running</li>
          <li>Drove feature planning from user research through development prioritization</li>
          <li>Aligned roadmap with company strategy and set realistic delivery expectations</li>
        </ul>
      </GlassCard>

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">🔧</div>
        <h3 class="pui-glass-card__title">Software Engineer 2</h3>
        <p class="card-period">Anglepoint · Aug 2018 – Oct 2020</p>
        <ul class="card-bullets">
          <li>Migrated the majority of an enterprise codebase from AngularJS to Angular</li>
          <li>Built REST APIs and integrated third-party services</li>
          <li>Full stack development on a proprietary project management platform</li>
          <li>Established consistent visual design system across the product</li>
        </ul>
      </GlassCard>

    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills" class="skills-outer">
  <div class="section skills-section">
    <EyebrowPill icon={false}>Tech Stack</EyebrowPill>
    <h2 class="section-heading">Tools I reach for</h2>
  </div>
  <LogoMarquee logos={skills} gap={48} pauseOnHover speed={35} />
</section>

<!-- CONTACT -->
<section id="contact" class="contact-section">
  <p class="contact-eyebrow">Let's talk.</p>
  <h2 class="contact-heading">
    <GradientText>Get in touch</GradientText>
  </h2>
  <div class="contact-buttons">
    <a
      href="https://github.com/nick-d-brown"
      target="_blank"
      rel="noopener noreferrer"
      class="pui-btn pui-btn--glow pui-btn--lg"
    >GitHub</a>
    <a
      href="https://www.linkedin.com/in/nicholasd-brown/"
      target="_blank"
      rel="noopener noreferrer"
      class="pui-btn pui-btn--ghost pui-btn--lg"
    >LinkedIn</a>
    <a href="mailto:n.brown.professional@gmail.com" class="pui-btn pui-btn--ghost pui-btn--lg">
      Email Me
    </a>
  </div>
</section>
