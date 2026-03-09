<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Yards to Meters Converter</title>
  <meta name="description" content="Read how the Yards to Meters Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:title" content="Privacy Policy | Yards to Meters Converter" />
  <meta property="og:description" content="Read how the Yards to Meters Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Yards to Meters Converter</strong>, a simple, client-side web utility for converting between imperial yards and metric meters with high precision. We (“we,” “us,” or “our”) are deeply committed to protecting your privacy. This tool operates <strong>entirely in your browser</strong> — no information you enter is ever sent to us or any third party. This Privacy Policy explains our zero-data-collection approach in clear terms so you can use the converter with complete confidence.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because the Yards to Meters Converter runs <strong>exclusively client-side</strong>, we do not collect, store, or have access to any of the following:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, phone numbers, or any other identifying details.</li>
      <li><strong>Input Values</strong> — any yards or meters numbers you type or paste remain solely on your device.</li>
      <li><strong>Technical Data</strong> — IP addresses, browser fingerprints, device types, operating systems, or approximate location.</li>
      <li><strong>Usage Analytics</strong> — session duration, conversion counts, timestamps, or any behavioral tracking.</li>
      <li><strong>Cookies or Local Identifiers</strong> — we do not set cookies, use localStorage for tracking, or employ any persistent identifiers.</li>
    </ul>
    <p>Your conversions never leave your browser. There are no servers involved in processing your input.</p>

    <h2>3. How the Tool Operates</h2>
    <p>All calculations happen using standard JavaScript math operations within your current browser tab. When you type a value:</p>
    <ul>
      <li>The conversion is performed instantly using the fixed factor <strong>1 yard = 0.9144 meters</strong>.</li>
      <li>Results are displayed to five decimal places for maximum transparency.</li>
      <li>Any temporary data (such as the current input value) exists only in memory or browser form fields and is discarded when you close the tab or refresh.</li>
    </ul>
    <p>No network requests are made during normal use. The site is static and hosted via GitHub Pages or similar infrastructure with no backend.</p>

    <h2>4. Third-Party Services and Content Delivery</h2>
    <p>We use Bootstrap via a public CDN for styling and layout. CDNs may log standard HTTP request metadata (IP, user-agent, etc.) for operational purposes — this is outside our control and not linked to your conversions. No analytics, advertising, or tracking scripts are included.</p>

    <h2>5. Data Security</h2>
    <p>Since we collect nothing, there is no database or server to secure on our end. We recommend you:</p>
    <ul>
      <li>Use up-to-date browsers with strong security settings.</li>
      <li>Avoid entering sensitive numbers if your device is shared or untrusted.</li>
    </ul>

    <h2>6. Children’s Privacy</h2>
    <p>The tool is not directed to children under 13. We do not knowingly process data from children.</p>

    <h2>7. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Updates will appear here with a new effective date. Continued use after changes constitutes acceptance.</p>

    <p class="italic-note">Our <strong>no-data-collection promise</strong> is the foundation of this tool. Your measurements stay yours alone.</p>
  </article>
</div>

<style>
  /* Reuse the same prose styling as your blog posts */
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