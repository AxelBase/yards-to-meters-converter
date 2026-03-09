<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Welcome to the Yards ↔ Meters Converter',
      description: 'A fast, privacy-first, browser-only tool for accurate length conversions between imperial yards and metric meters — always precise to five decimal places.'
    },
    {
      href: '/blog/posts/post2',
      title: 'Understanding the Exact Conversion Factor',
      description: 'Why we use 1 yard = 0.9144 meters exactly, how this international standard ensures consistency, and what it means for real-world measurements.'
    },
    {
      href: '/blog/posts/post3',
      title: 'How Live Bidirectional Conversion Works',
      description: 'See how the tool instantly updates both fields as you type — no buttons, no delays, just smooth, reactive math running entirely in your browser.'
    },
    {
      href: '/blog/posts/post4',
      title: 'Why Five Decimal Places Matter',
      description: 'Exploring precision in unit conversion: when rounding errors appear, why five decimals provide trustworthy results for most practical applications.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Common Use Cases: Sports, Construction & More',
      description: 'Real-world examples — converting football field lengths, fabric measurements, running track distances, or room dimensions between yards and meters.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Handling Edge Cases and Invalid Input',
      description: 'What happens when you enter non-numeric values, very large numbers, or leave a field empty — designed to stay calm, clear, and user-friendly.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Comparing Yards and Meters in Everyday Scenarios',
      description: 'Quick visual intuition: how many yards in a 100-meter sprint, how long is a 50-yard football field in meters, and other relatable comparisons.'
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Learn how to get the most accurate and practical conversions between yards and meters." />
</svelte:head>

<div class="container py-5 blog-index" in:fly={{ y: 20, duration: 600 }}>
  <header class="blog-header text-center mb-5">
    <span class="badge-accent mb-3">Unit Conversion Guides</span>
    <h1 class="fw-bold mb-3">AxelBase Insights</h1>
    <p class="subtitle lead text-muted">
      Practical guides, accuracy explanations, and real-world tips for converting between imperial yards and metric meters.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
          <div class="card-body d-flex flex-column p-4">
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description text-muted flex-grow-1">{post.description}</p>
            <div class="read-more mt-3 d-flex align-items-center">
              <span>Read article</span>
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="currentColor" class="bi bi-arrow-right-short ms-1" viewBox="0 0 16 16">
                <path fill-rule="evenodd" d="M4 8a.5.5 0 0 1 .5-.5h5.793L8.146 5.354a.5.5 0 1 1 .708-.708l3 3a.5.5 0 0 1 0 .708l-3 3a.5.5 0 0 1-.708-.708L10.293 8.5H4.5A.5.5 0 0 1 4 8"/>
              </svg>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-index {
    min-height: 80vh;
  }

  .badge-accent {
    display: inline-block;
    background: #f9f0f6; /* Light Signal Violet tint */
    color: #924E7D;
    padding: 6px 16px;
    border-radius: 50px;
    font-weight: 700;
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .blog-header h1 {
    font-size: clamp(2.5rem, 5vw, 3.5rem);
    color: #924E7D;
  }

  .subtitle {
    max-width: 650px;
    margin: 0 auto;
    font-weight: 400;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  .post-card {
    background: #ffffff;
    border: 1px solid rgba(146, 78, 125, 0.1);
    border-radius: 24px;
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.02);
  }

  .post-card:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: 0 20px 40px rgba(146, 78, 125, 0.1) !important;
    border-color: #924E7D;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    line-height: 1.3;
    margin-bottom: 1rem;
    color: #333;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: #924E7D;
  }

  .post-description {
    font-size: 1rem;
    line-height: 1.6;
    display: -webkit-box;
    -webkit-line-clamp: 3; /* Clips text after 3 lines */
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .read-more {
    font-weight: 700;
    color: #924E7D;
    font-size: 0.95rem;
  }

  .read-more svg {
    transition: transform 0.3s ease;
  }

  .post-card:hover .read-more svg {
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>