<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Precision Angle Converter</title>
  <meta name="description" content="The Precision Angle Converter is a fully client-side tool that collects no personal data, usage information, or input values of any kind." />
  <meta property="og:title" content="Privacy Policy | Precision Angle Converter" />
  <meta property="og:description" content="The Precision Angle Converter is a fully client-side tool that collects no personal data, usage information, or input values of any kind." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 16, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Precision Angle Converter</strong>, a lightweight, browser-based utility for converting angles between degrees, radians, gradians, turns, arcminutes, arcseconds, milliarcseconds, microarcseconds, nanoarcseconds, and more. This tool is developed and maintained as a <strong>static, client-side application</strong> with no backend servers. We are deeply committed to user privacy. Because all processing happens <strong>exclusively in your browser</strong>, <strong>we collect, store, transmit, or process zero personal data or user input</strong>. This Privacy Policy explains our practices in full transparency.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We do not collect any information from you, including:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, emails, addresses, or any identifiers</li>
      <li><strong>Device or Network Data</strong> — IP addresses, browser fingerprints, device type, screen resolution, or location</li>
      <li><strong>Usage Analytics</strong> — page views, session duration, click events, or conversion patterns</li>
      <li><strong>Input Content</strong> — any angle values you enter are processed only locally and never leave your device</li>
      <li><strong>Cookies or Tracking</strong> — we do not set cookies, use localStorage for tracking, or employ any analytics scripts</li>
    </ul>
    <p>Your entered values remain <strong>entirely on your device</strong> for the duration of your visit and are discarded when you close or refresh the page.</p>

    <h2>3. How the Tool Operates</h2>
    <p>All conversions use JavaScript and standard mathematical constants (e.g., <em>Math.PI</em>) executed client-side. No API calls, no external requests, and no server communication occur at any point. Temporary values may exist in browser memory during your session, but nothing is persisted or transmitted.</p>

    <h2>4. Third-Party Services and CDNs</h2>
    <p>The site loads Bootstrap CSS and icons via public CDNs. These CDNs may log standard HTTP request metadata (e.g., IP for caching), but this is outside our control and unrelated to the tool’s functionality. We do not embed trackers, ads, or analytics from any third party.</p>

    <h2>5. Data Security</h2>
    <p>Since we collect nothing, there is no data to secure on our end. We recommend using a modern, updated browser and avoiding public networks when entering sensitive values (though none are collected here). Security of your device and browser is your responsibility.</p>

    <h2>6. Children’s Privacy</h2>
    <p>This tool is not directed at children under 13. We do not knowingly collect data from children. If you believe a child has used the service, please contact us.</p>

    <h2>7. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Updates will appear on this page with a new effective date. Continued use constitutes acceptance of changes.</p>

    <h2>8. Contact</h2>
    <p>For questions about this policy, reach out via the project’s public repository or contact form (if available).</p>

    <p class="italic-note"><em>By using the Precision Angle Converter, you acknowledge that no personal data is collected, aligning with our strict privacy-first design.</em></p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>