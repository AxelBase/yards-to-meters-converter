<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Yards to Meters Converter</title>
  <meta name="description" content="Review the Terms and Conditions for using the Yards to Meters Converter — a free, client-side, no-warranty utility." />
  <meta property="og:title" content="Terms and Conditions | Yards to Meters Converter" />
  <meta property="og:description" content="Review the Terms and Conditions for using the Yards to Meters Converter — a free, client-side, no-warranty utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Yards to Meters Converter</strong> (the “Service”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, please do not use the Service. These Terms govern your use of this free, client-side web utility for converting between yards and meters.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>static, browser-only tool</strong> that performs mathematical conversions using the exact international standard <strong>1 yard = 0.9144 meters</strong>. All processing occurs on your device. No account, login, or personal information is required. Results are displayed to five decimal places for informational purposes only.</p>

    <h2>3. No Warranty – Use at Your Own Risk</h2>
    <p>The Service is provided “as is” and “as available” <strong>without any warranties</strong>, express or implied, including but not limited to accuracy, reliability, fitness for a particular purpose, or non-infringement. We do not guarantee that:</p>
    <ul>
      <li>Conversions will be error-free or suitable for any specific use.</li>
      <li>The Service will be uninterrupted or available at all times.</li>
      <li>Browser math operations will match specialized scientific software.</li>
    </ul>
    <p>You assume all risk when relying on the output for critical decisions.</p>

    <h2>4. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, consequential, or punitive damages arising from your use of — or inability to use — the Service, even if advised of the possibility of such damages. This includes, but is not limited to, errors in measurement, financial loss, property damage, or personal injury claims related to incorrect conversions.</p>

    <h2>5. Prohibited Uses</h2>
    <p>You agree not to:</p>
    <ul>
      <li>Use the Service for any illegal purpose or in violation of any applicable law.</li>
      <li>Attempt to reverse-engineer, copy, or create derivative works of the client-side code beyond fair personal use.</li>
      <li>Impersonate any person or misrepresent your affiliation with the Service.</li>
    </ul>

    <h2>6. Intellectual Property</h2>
    <p>The design, layout, and original text of the Service are protected by copyright. You may not reproduce or distribute the site for commercial purposes without written permission. The conversion factor (0.9144) is a public-domain standard and not subject to proprietary claims.</p>

    <h2>7. Changes to the Service or Terms</h2>
    <p>We may modify, suspend, or discontinue the Service at any time without notice or liability. We may also update these Terms; continued use after changes constitutes acceptance of the revised Terms.</p>

    <h2>8. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site is hosted (currently under U.S. law principles for static GitHub Pages hosting), without regard to conflict-of-law rules.</p>

    <h2>9. Contact</h2>
    <p>For questions about these Terms, please use any contact method listed on the site (if provided).</p>

    <p class="italic-note">The Yards to Meters Converter is offered free of charge with <strong>no guarantees or warranties</strong>. Use responsibly and verify critical measurements independently.</p>
  </article>
</div>

<style>
  /* Identical prose styling as Privacy page and blog posts */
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