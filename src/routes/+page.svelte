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
    { kind: 'text', label: 'Svelte / SvelteKit' },
    { kind: 'text', label: 'TypeScript' },
    { kind: 'text', label: 'Angular' },
    { kind: 'text', label: 'C# / ASP.NET' },
    { kind: 'text', label: 'REST APIs' },
    { kind: 'text', label: 'MS SQL Server' },
    { kind: 'text', label: 'RxJS' },
    { kind: 'text', label: 'HTML & CSS' },
    { kind: 'text', label: 'LESS / SCSS' },
    { kind: 'text', label: 'Webpack' },
    { kind: 'text', label: 'Node.js' },
    { kind: 'text', label: 'Azure DevOps' },
    { kind: 'text', label: 'Git' },
    { kind: 'text', label: 'Agile / Scrum' },
    { kind: 'text', label: 'LaunchDarkly' },
  ];
</script>

<svelte:head>
  <title>Nick Brown — Software Engineer</title>
  <meta name="description" content="Nick Brown is a Software Engineer 3 with 5+ years of enterprise experience and a rare PM → engineering arc. Angular, TypeScript, C#, ASP.NET." />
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
    <EyebrowPill>Software Engineer · Filevine · Open to opportunities</EyebrowPill>

    <h1 class="hero-name">
      <GradientText>Nick Brown</GradientText>
    </h1>

    <p class="hero-role">
      <WordRoll
        words={['Software Engineer', 'Frontend Specialist', 'Product-Minded Engineer', 'Technical Lead']}
        gradient
        intervalMs={2500}
      />
    </p>

    <p class="hero-sub">
      I've shipped the roadmap and written the code to build it.<br />
      That combination is rarer than it sounds.
    </p>

    <div class="hero-actions">
      <a href="#about" class="pui-btn pui-btn--glow pui-btn--lg">Learn More</a>
      <a
        href="https://www.linkedin.com/in/nicholasd-brown/"
        target="_blank"
        rel="noopener noreferrer"
        class="pui-btn pui-btn--ghost pui-btn--lg"
      >LinkedIn</a>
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
      <span class="stat-label">Years of Engineering</span>
    </div>
    <div class="stat-item">
      <span class="stat-number">
        <StatCounter target={33} durationMs={1500} format={(n) => `${n}%`} />
      </span>
      <span class="stat-label">MAU Growth as PM</span>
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
  <h2 class="section-heading">The longer version</h2>
  <div class="about-text">
    <p>
      Most engineers know <em>what</em> to build. Fewer know <em>why it matters</em> — or how
      to fight for the right thing when timelines, stakeholders, and competing priorities all
      pull in different directions.
    </p>
    <p>
      I spent two years as a <strong>Product Manager at Anglepoint</strong> before returning to
      engineering as an SE3. That stretch — sitting in user research sessions, writing specs,
      defending roadmap decisions to leadership, and watching features live or die in the
      market — fundamentally changed how I write code. I build things I've personally seen
      users struggle with. I scope features with the delivery pressure of someone who's been
      accountable for the timeline. I review PRs knowing what the feature is trying to do, not
      just whether the syntax compiles.
    </p>
    <p>
      On the technical side, I've spent five years as a full stack engineer on an enterprise
      <strong>Software Asset Management platform</strong> — the kind of product where correctness
      matters, scale is a given, and "it worked in dev" is never a good enough answer. I led a
      full AngularJS-to-Angular migration with one other engineer, built REST APIs consumed by
      thousands of users, and acted as the frontend subject matter expert across multiple
      subsystems during a major .NET solution migration.
    </p>
    <p>
      I'm currently a Software Engineer at <strong>Filevine</strong> — a legal operations
      platform built for law firms — working on the frontend with Svelte and TypeScript. It's
      a different domain than enterprise SAM, but the same discipline: complex data, real
      users, and software that has to work.
    </p>
    <p>
      I'm also open to what's next.
    </p>
    <p class="about-hobbies">
      When I'm not at a keyboard: Road biking · Mountain biking · Trail running ·
      Paddle boarding · RV travels · Opinionated beer tasting
    </p>
  </div>
</section>

<!-- DIFFERENTIATORS -->
<section class="section diff-section">
  <EyebrowPill icon={false}>What I bring</EyebrowPill>
  <h2 class="section-heading">Why it's different</h2>
  <div class="diff-grid">

    <GlassCard glowOnHover>
      <div class="pui-glass-card__icon">🧭</div>
      <h3 class="pui-glass-card__title">Product intuition, built in.</h3>
      <p class="pui-glass-card__body">
        Two years owning a product roadmap means I understand what features are worth fighting
        for, how to scope against real constraints, and how engineering decisions ripple into
        user outcomes. I don't need product to explain why something matters — I already know.
      </p>
    </GlassCard>

    <GlassCard glowOnHover>
      <div class="pui-glass-card__icon">⚙️</div>
      <h3 class="pui-glass-card__title">Frontend depth, not breadth.</h3>
      <p class="pui-glass-card__body">
        Angular specialist with five years on a complex, multi-subsystem enterprise application.
        I've done the full AngularJS-to-Angular migration, owned the frontend architecture,
        and shipped features that had to work for thousands of users from day one. I write code
        that the next engineer will thank you for.
      </p>
    </GlassCard>

    <GlassCard glowOnHover>
      <div class="pui-glass-card__icon">🤝</div>
      <h3 class="pui-glass-card__title">Engineering culture, not just code.</h3>
      <p class="pui-glass-card__body">
        I've mentored junior engineers, conducted code reviews with an eye for growth rather
        than just correctness, and contributed to hiring decisions. I care about the team
        around me as much as the codebase. Good culture compounds.
      </p>
    </GlassCard>

  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience" class="experience-outer">
  <div class="section experience-section">
    <EyebrowPill icon={false}>Experience</EyebrowPill>
    <h2 class="section-heading">Where I've been</h2>
    <div class="experience-grid">

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">⚖️</div>
        <h3 class="pui-glass-card__title">Software Engineer</h3>
        <p class="card-period">Filevine · Sep 2024 – Present · Remote</p>
        <ul class="card-bullets">
          <li>
            Frontend engineer on a legal operations platform used by thousands of law firms —
            AI-powered case management, document automation, intake, and deadline tracking
          </li>
          <li>
            Building with Svelte and TypeScript, applying years of enterprise Angular
            experience to a modern reactive stack
          </li>
          <li>
            Shipping product in a fully remote, fast-moving legal tech company where the
            software directly shapes how legal professionals do their work every day
          </li>
        </ul>
      </GlassCard>

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">⚡</div>
        <h3 class="pui-glass-card__title">Software Engineer 3</h3>
        <p class="card-period">Anglepoint · Nov 2022 – Sep 2024</p>
        <ul class="card-bullets">
          <li>
            Frontend subject matter expert on a major .NET solution migration — responsible for
            two subsystems from architecture decisions through deployment
          </li>
          <li>
            Led multiple features end-to-end: requirements, implementation, code review, and
            rollout, with full accountability for delivery
          </li>
          <li>
            Mentored junior engineers through code reviews focused on building understanding,
            not just fixing bugs
          </li>
          <li>
            Joined the engineering hiring panel — interviewed candidates, reviewed resumes,
            and helped define what "good" looks like at the SE level
          </li>
        </ul>
      </GlassCard>

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">📈</div>
        <h3 class="pui-glass-card__title">Product Manager</h3>
        <p class="card-period">Anglepoint · Oct 2020 – Nov 2022</p>
        <ul class="card-bullets">
          <li>
            Grew monthly active users by 33% through a combination of targeted feature work,
            user research, and tighter alignment between product and engineering
          </li>
          <li>
            Led the product through Gartner industry leader recognition two years in a row —
            coordinating positioning, roadmap, and delivery across the company
          </li>
          <li>
            Built the feedback loop between users and the engineering team: synthesized
            qualitative research into actionable specs with clear acceptance criteria
          </li>
          <li>
            Managed competing stakeholder priorities and set realistic timelines that the
            engineering team could actually hit
          </li>
        </ul>
      </GlassCard>

      <GlassCard glowOnHover>
        <div class="pui-glass-card__icon">🔧</div>
        <h3 class="pui-glass-card__title">Software Engineer 2</h3>
        <p class="card-period">Anglepoint · Aug 2018 – Oct 2020</p>
        <ul class="card-bullets">
          <li>
            Co-led the migration of a large enterprise codebase from AngularJS to Angular —
            two engineers, live production product, no big-bang rewrite
          </li>
          <li>
            Worked as a full stack engineer: Angular on the frontend, C#/ASP.NET on the back,
            MS SQL Server for data — across a proprietary project management platform
          </li>
          <li>
            Built and consumed REST APIs, integrated third-party publisher data sources, and
            reviewed and adopted new npm and NuGet packages into the stack
          </li>
          <li>
            Championed a consistent visual design system — standardized fonts, spacing,
            components, and layout patterns that made the product feel like one thing
          </li>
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
  <p class="contact-eyebrow">Open to what's next.</p>
  <h2 class="contact-heading">
    <GradientText>Let's talk</GradientText>
  </h2>
  <p class="contact-sub">
    Whether you're hiring, collaborating, or just want to argue about frontend architecture —
    I'm easy to reach.
  </p>
  <div class="contact-buttons">
    <a
      href="https://www.linkedin.com/in/nicholasd-brown/"
      target="_blank"
      rel="noopener noreferrer"
      class="pui-btn pui-btn--glow pui-btn--lg"
    >LinkedIn</a>
    <a href="mailto:n.brown.professional@gmail.com" class="pui-btn pui-btn--ghost pui-btn--lg">
      Email Me
    </a>
    <a
      href="https://github.com/nick-d-brown"
      target="_blank"
      rel="noopener noreferrer"
      class="pui-btn pui-btn--ghost pui-btn--lg"
    >GitHub</a>
  </div>
</section>
