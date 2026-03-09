<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const YARD_TO_METER_FACTOR = 0.9144;

  let yards = '';
  let meters = '';

  function updateFromYards() {
    meters = (yards === '' || isNaN(yards)) ? '' : (Number(yards) * YARD_TO_METER_FACTOR).toFixed(5);
  }

  function updateFromMeters() {
    yards = (meters === '' || isNaN(meters)) ? '' : (Number(meters) / YARD_TO_METER_FACTOR).toFixed(5);
  }
</script>

<svelte:head>
  <title>Yards to Meters Converter – Precise, Live, Client-Side Conversion</title>
  <meta name="description" content="Convert yards to meters and meters to yards instantly with 5-decimal precision. Free, private, browser-only tool using the exact 1 yard = 0.9144 meters standard. No data collection, no ads." />
  <meta name="keywords" content="yards to meters, meters to yards, unit converter, length conversion, imperial to metric, precise converter, live conversion" />
  
  <meta property="og:title" content="Yards to Meters Converter – Accurate & Instant" />
  <meta property="og:description" content="Free client-side tool for bidirectional yards ↔ meters conversion with five decimal places. 100% private – nothing leaves your browser." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" />

  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Yards to Meters Converter – Precise & Private" />
  <meta name="twitter:description" content="Instant, 5-decimal accurate conversion between yards and meters. Runs entirely in your browser – zero tracking." />
</svelte:head>

<div class="container py-5" in:fly={{ y: 30, duration: 800 }}>
  
  <section id="home" class="row justify-content-center mb-5">
    <div class="col-lg-6 text-center">
      <h1 class="display-5 fw-bold mb-4" style="color: var(--brand-violet)">Yards to Meters</h1>
      
      <div class="converter-card p-5 shadow-lg">
        <div class="mb-4 text-start">
          <!-- svelte-ignore a11y_label_has_associated_control -->
          <label class="form-label fw-bold small text-uppercase">Yards (yd)</label>
          <input type="number" class="form-control bubbly-input" bind:value={yards} on:input={updateFromYards} placeholder="0.00">
        </div>

        <div class="swap-icon my-3">⇅</div>

        <div class="mb-4 text-start">
          <!-- svelte-ignore a11y_label_has_associated_control -->
          <label class="form-label fw-bold small text-uppercase">Meters (m)</label>
          <input type="number" class="form-control bubbly-input" bind:value={meters} on:input={updateFromMeters} placeholder="0.00">
        </div>

        <div class="info-tag">1 yd = 0.9144 m</div>
      </div>
    </div>
  </section>

  <hr class="my-5 opacity-0">

<section id="about" class="py-5">
  <h2 class="fw-bold mb-4" style="color: var(--brand-violet)">About This Converter</h2>
  <div class="lead mb-4">
    A clean, fast, and uncompromising tool built for anyone who needs reliable length conversions between imperial yards and metric meters.
  </div>

  <p>
    The Yards to Meters Converter exists to solve a simple but persistent problem: most online unit converters are cluttered, slow, or unnecessarily invasive. We created a minimalist alternative that prioritizes three things: <strong>accuracy</strong>, <strong>speed</strong>, and <strong>privacy</strong>.
  </p>

  <p>
    Every calculation uses the internationally accepted exact conversion factor: <strong>1 yard = 0.9144 meters</strong>. This value has been the legal standard since 1959 and remains unchanged today. By sticking to this precise figure and performing all math in your browser, the tool guarantees consistent, reproducible results no matter where or when you use it.
  </p>

  <p>
    Results are always displayed to <strong>five decimal places</strong>. This is not arbitrary. Many everyday converters round to two or three decimals, which hides small but cumulative differences that matter in construction, surveying, athletics, textiles, education, and large-scale planning. Five decimals give you the full picture so you can round intelligently for your specific purpose rather than having rounding forced upon you.
  </p>

  <p>
    The interface is deliberately simple: two large input fields, live bidirectional updates, and a clear reminder of the conversion factor. Type in yards and meters updates instantly. Type in meters and yards updates instantly. No buttons, no forms, no waiting. If you enter something invalid or clear a field, both sides reset gracefully — no misleading stale values.
  </p>

  <p>
    Privacy is non-negotiable. This is a <strong>100% client-side static site</strong>. Nothing you type is ever sent to a server. There are no analytics trackers, no cookies for profiling, no advertising networks, and no logging of usage. Your measurements — whether they are room dimensions, fabric lengths, race distances, or fence runs — stay on your device and nowhere else.
  </p>

  <p>
    The tool is completely free with no registration, no premium tiers, and no hidden upsells. It was created because accurate, private, and frictionless unit conversion should be a basic right on the web — not a product wrapped in surveillance or paywalls.
  </p>

  <p>
    Whether you are a builder comparing material quotes, a coach aligning training distances, a student learning unit systems, a sewer working across pattern languages, or just someone curious about how long a football field really is in meters, this converter is here to help — quietly, quickly, and accurately.
  </p>

  <p class="text-muted mt-4">
    <em>Because the best tools disappear into the background and let you focus on what matters.</em>
  </p>
</section>

<section id="how-to-use" class="py-5 bg-light rounded-4 px-4">
  <h2 class="fw-bold mb-4">How to Use the Converter</h2>

  <p class="lead mb-4">
    The interface is intentionally minimal so you can start converting within seconds.
  </p>

  <ol class="list-group list-group-numbered mb-4">
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Locate the two input fields</strong><br>
      You will see one labeled “Yards (yd)” and one labeled “Meters (m)”. Both fields accept numbers (positive, negative, or zero) and update in real time.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Type or paste a value</strong><br>
      Click into either box and begin typing. As soon as you enter a valid number, the opposite field instantly shows the converted result — no need to press Enter or click anything.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Watch it work both ways</strong><br>
      Change the yards value → meters updates. Change the meters value → yards updates. You can go back and forth freely to compare or fine-tune.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Handle invalid input gracefully</strong><br>
      If you type letters, symbols, or leave the field empty, both fields clear or stay blank. This prevents confusion from showing incorrect or outdated results.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Read the reference note</strong><br>
      At the bottom of the card you will always see: “1 yard = 0.9144 meters”. This is the exact factor being used — full transparency, no surprises.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Use on any device</strong><br>
      The layout is mobile-friendly. On phones, the fields stack vertically but the live updating behaves exactly the same. Zoom and keyboard input work smoothly.
    </li>
    <li class="list-group-item border-0 bg-transparent ps-0">
      <strong>Copy or compare results</strong><br>
      You can highlight and copy the converted value directly from the field. There is no export button because the tool is intentionally kept simple.
    </li>
  </ol>

  <p class="text-muted">
    That is it. No tutorials, no sign-ups, no waiting for page loads. Just type and see accurate results immediately — every time.
  </p>

  <p class="mt-4">
    <em>Pro tip: Because updates happen on every keystroke, you can hold down the backspace key or use the arrow keys to fine-tune a number and watch the conversion change smoothly in real time.</em>
  </p>
</section>

<section id="faq" class="py-5">
  <h2 class="fw-bold mb-4">Frequently Asked Questions</h2>

  <div class="accordion" id="faqAccordion">

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
          Is the converter really free?
        </button>
      </h2>
      <div id="faq1" class="accordion-collapse collapse show">
        <div class="accordion-body">
          Yes — completely free, forever. There are no premium features, no subscriptions, no paywalls, and no advertisements. The tool is offered as a public utility because accurate unit conversion should not be locked behind monetization.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
          Why show five decimal places?
        </button>
      </h2>
      <div id="faq2" class="accordion-collapse collapse">
        <div class="accordion-body">
          Rounding too early hides small differences that can accumulate in larger measurements or chained calculations. Five decimals provide the full precision of the exact 0.9144 factor so you can decide how much to round for your use case — rather than having the tool decide for you.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
          Is my data private?
        </button>
      </h2>
      <div id="faq3" class="accordion-collapse collapse">
        <div class="accordion-body">
          Yes — 100%. The converter runs entirely in your browser (client-side only). No numbers you enter are ever sent to a server, logged, tracked, or stored anywhere outside your device. There are no analytics scripts, cookies for tracking, or third-party services collecting usage data.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
          What happens with invalid input?
        </button>
      </h2>
      <div id="faq4" class="accordion-collapse collapse">
        <div class="accordion-body">
          If you type letters, symbols, or leave a field blank, both fields clear or remain empty. This prevents misleading or stale results. The moment valid numeric input returns, live conversion resumes instantly.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
          Can I use negative numbers or zero?
        </button>
      </h2>
      <div id="faq5" class="accordion-collapse collapse">
        <div class="accordion-body">
          Yes. Negative values convert normally (useful for offsets or direction). Zero converts to zero in both directions. The math handles all real numbers within standard browser precision limits.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
          Why no mobile app or desktop version?
        </button>
      </h2>
      <div id="faq6" class="accordion-collapse collapse">
        <div class="accordion-body">
          Because it is already a lightweight web app that works offline after the first visit (if your browser caches it) and requires no installation. Bookmark it on your phone home screen — it behaves like an app without the download.
        </div>
      </div>
    </div>

    <div class="accordion-item">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#faq7">
          How accurate is the conversion?
        </button>
      </h2>
      <div id="faq7" class="accordion-collapse collapse">
        <div class="accordion-body">
          It uses the exact legal definition (1 yd = 0.9144 m) with floating-point arithmetic that is more than sufficient for any practical purpose. Results match official standards and scientific references to the displayed precision.
        </div>
      </div>
    </div>

  </div>

  <p class="text-muted mt-4">
    <em>Still have a question? Feel free to reach out — although most answers come down to: type a number and watch the magic happen, privately and precisely.</em>
  </p>
</section>

</div>

<style>
  .converter-card {
    background: white;
    border-radius: 30px;
    border: 1px solid var(--brand-violet-light);
  }

  .bubbly-input {
    border-radius: 15px;
    padding: 15px;
    border: 2px solid #eee;
    font-size: 1.2rem;
    font-weight: 600;
    transition: var(--transition-smooth);
  }

  .bubbly-input:focus {
    border-color: var(--brand-violet);
    box-shadow: 0 0 0 4px var(--brand-violet-light);
    outline: none;
  }

  .swap-icon {
    font-size: 2rem;
    color: var(--brand-violet);
    background: var(--brand-violet-light);
    width: 50px;
    height: 50px;
    line-height: 50px;
    border-radius: 50%;
    margin: 0 auto;
  }

  .info-tag {
    background: var(--brand-violet-light);
    color: var(--brand-violet);
    display: inline-block;
    padding: 5px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.85rem;
  }
</style>