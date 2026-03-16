<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { href: '/blog/posts/post1', icon: 'bi-compass', title: 'Introducing the Precision Angle Converter', description: 'An overview of this fast, client-side tool that converts angles across all major and scientific units with live updates and exactly 5 decimal places of precision.' },
    { href: '/blog/posts/post2', icon: 'bi-lightning-charge', title: 'How Live Bidirectional Conversion Works', description: 'A deep dive into the real-time update mechanism: any field triggers instant recalculation to radians internally, then to every other unit without page reloads.' },
    { href: '/blog/posts/post3', icon: 'bi-gear-wide-connected', title: 'Getting Started with Any Angle Unit', description: 'Step-by-step guide to entering values in degrees, radians, arcseconds, or nanoarcseconds and watching all fields update simultaneously in real time.' },
    { href: '/blog/posts/post4', icon: 'bi-hash', title: 'Understanding the 5-Decimal Precision and Rounding', description: 'Explaining how displayed values are formatted to exactly 5 decimal places while preserving full JavaScript double-precision accuracy during calculations.' },
    { href: '/blog/posts/post5', icon: 'bi-list-ul', title: 'The Complete List of Supported Angle Units', description: 'Detailed coverage of every unit included — from degrees and gradians to milliarcseconds, microarcseconds, nanoarcseconds, and why radian is the internal base.' },
    { href: '/blog/posts/post6', icon: 'bi-telescope', title: 'Using the Tool for Astronomy and High-Precision Work', description: 'Practical examples of converting tiny angles like microarcseconds or nanoarcseconds, common in interferometry, astrometry, and optical measurements.' },
    { href: '/blog/posts/post7', icon: 'bi-arrow-counterclockwise', title: 'Resetting Fields and Handling Invalid Inputs', description: 'How the converter gracefully clears all fields on invalid or empty input and provides a one-click reset for starting fresh conversions.' }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Explore guides and technical details about high-precision angle conversion." />
</svelte:head>

<div class="container py-5 blog-index" in:fly={{ y: 30, duration: 800 }}>
  <header class="blog-header text-center mb-5">
    <div class="badge rounded-pill bg-white text-dark shadow-sm px-3 py-2 mb-3 text-uppercase fw-bold letter-spacing">
      Knowledge Base
    </div>
    <h1 class="display-4 fw-bold mb-3 header-title">
      Angle Converter Insights
    </h1>
    <p class="lead text-muted mx-auto" style="max-width: 720px;">
      In-depth explanations, usage tips, and technical details about converting angles with extreme accuracy across scientific units.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 400, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
          <div class="card-body d-flex flex-column p-4">
            <div class="icon-circle mb-3">
              <i class="bi {post.icon}"></i>
            </div>
            <h2 class="post-title h5 fw-bold mb-3">{post.title}</h2>
            <p class="post-description flex-grow-1 mb-4">
              {post.description}
            </p>
            <div class="mt-auto d-flex align-items-center read-more-wrapper">
              <span class="read-more fw-bold">Read Article</span>
              <i class="bi bi-arrow-right ms-2 arrow-icon"></i>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .letter-spacing {
    letter-spacing: 1px;
    font-size: 0.75rem;
  }

  .header-title {
    color: #3d3a2b;
  }

  .blog-index {
    padding-bottom: 8rem;
  }

  /* Grid Layout */
  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  /* Card Styling (Bubbly & Smooth) */
  .post-card {
    background: rgba(255, 255, 255, 0.5) !important;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 24px;
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .post-card:hover {
    transform: translateY(-10px);
    background: #ffffff !important;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.05) !important;
  }

  /* Icon Circle */
  .icon-circle {
    width: 50px;
    height: 50px;
    background: #3d3a2b;
    color: #EAE6CA;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 16px;
    font-size: 1.5rem;
    transition: transform 0.3s ease;
  }

  .post-card:hover .icon-circle {
    transform: rotate(-10deg) scale(1.1);
  }

  .post-title {
    color: #3d3a2b;
    line-height: 1.4;
  }

  .post-description {
    color: #6c757d;
    font-size: 0.95rem;
    line-height: 1.6;
  }

  /* Read More Animation */
  .read-more {
    color: #3d3a2b;
    font-size: 0.9rem;
  }

  .arrow-icon {
    transition: transform 0.3s ease;
    color: #3d3a2b;
  }

  .post-card:hover .arrow-icon {
    transform: translateX(8px);
  }

  /* Responsive Adjustments */
  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>