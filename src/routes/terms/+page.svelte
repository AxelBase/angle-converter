<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Precision Angle Converter</title>
  <meta name="description" content="Terms of use for the Precision Angle Converter – a free, client-side, no-warranty angle conversion tool provided as-is." />
  <meta property="og:title" content="Terms and Conditions | Precision Angle Converter" />
  <meta property="og:description" content="Terms of use for the Precision Angle Converter – a free, client-side, no-warranty angle conversion tool provided as-is." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 16, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Precision Angle Converter</strong> (the “Tool”), you agree to be bound by these Terms and Conditions. If you do not agree, do not use the Tool. These terms may be updated; continued use after changes constitutes acceptance.</p>

    <h2>2. Description of Service</h2>
    <p>The Tool is a <strong>free, open, client-side web utility</strong> that performs mathematical angle conversions in the user’s browser. It supports degrees, radians, gradians, turns, arcminutes, arcseconds, milliarcseconds, microarcseconds, nanoarcseconds, and related units with five-decimal-place output. <strong>No account, login, or data submission is required</strong>. All functionality is executed locally using JavaScript.</p>

    <h2>3. No Data Collection</h2>
    <p>As stated in our Privacy Policy, we collect <strong>no personal information, usage data, or input values</strong>. The Tool is <strong>stateless and serverless</strong>. You are solely responsible for any values you enter or results you copy/export.</p>

    <h2>4. Permitted Use</h2>
    <p>You may use the Tool for:</p>
    <ul>
      <li>Personal, educational, research, or professional angle conversions</li>
      <li>Non-commercial and commercial purposes (no restrictions on output usage)</li>
    </ul>
    <p><strong>Prohibited actions</strong> include attempting to reverse-engineer, overload, or interfere with the site, or using the Tool for illegal purposes.</p>

    <h2>5. Intellectual Property</h2>
    <p>The Tool’s design, code structure, and content (excluding third-party libraries like Bootstrap) are owned by the creator. You may fork, modify, or host your own copy under applicable open-source licenses if source is public. The name “Precision Angle Converter” and associated branding may not be used commercially without permission.</p>

    <h2>6. Disclaimer of Warranties</h2>
    <p>The Tool is provided <strong>“as is” and “as available”</strong> without warranties of any kind, express or implied, including accuracy, reliability, fitness for a particular purpose, or non-infringement. Mathematical conversions rely on JavaScript’s floating-point arithmetic; <strong>results are not certified or guaranteed for critical applications</strong> (e.g., navigation, medical, legal).</p>

    <h2>7. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any direct, indirect, incidental, consequential, or special damages arising from use or inability to use the Tool, even if advised of the possibility of such damages.</p>

    <h2>8. Indemnification</h2>
    <p>You agree to indemnify and hold harmless the Tool’s operator from any claims, losses, or damages arising from your use of the Tool or violation of these terms.</p>

    <h2>9. Governing Law</h2>
    <p>These terms are governed by the laws of the jurisdiction where the operator resides, without regard to conflict of law principles.</p>

    <h2>10. Changes and Termination</h2>
    <p>We may modify or discontinue the Tool at any time without notice. These terms may be updated; check this page periodically.</p>

    <p class="italic-note"><em>Use of the Precision Angle Converter is entirely at your own risk. We provide this free utility in good faith for educational and practical purposes.</em></p>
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