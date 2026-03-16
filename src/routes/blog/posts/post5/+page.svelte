<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>The Complete List of Supported Angle Units | Angle Converter Blog</title>
  <meta name="description" content="Detailed look at every angle unit in the Precision Angle Converter, from degrees and radians to nanoarcseconds, and why radians serve as the internal reference." />
  <meta property="og:title" content="The Complete List of Supported Angle Units | Angle Converter Blog" />
  <meta property="og:description" content="Detailed look at every angle unit in the Precision Angle Converter, from degrees and radians to nanoarcseconds, and why radians serve as the internal reference." />
  <meta property="og:url" content="{base}/blog/posts/post5" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>The Complete List of Supported Angle Units</p>
  </div>

  <article class="prose">
    <h1>The Complete List of Supported Angle Units</h1>

    <p class="post-meta">Published: March 18, 2026</p>

    <p>The Precision Angle Converter includes nine carefully selected angle units that cover the vast majority of needs in education, engineering, surveying, navigation, and scientific research. All conversions are handled live and bidirectionally, with radians chosen as the single internal reference unit to ensure mathematical consistency and maximum accuracy.</p>

    <h2>The Full Unit Set</h2>
    <p>Degrees remain the most familiar unit for everyday and educational use. Radians are the standard in mathematics, physics, and programming because they simplify many trigonometric formulas. Gradians, also called gons, appear frequently in surveying and civil engineering, especially in parts of Europe. Turns represent full rotations and are useful in mechanical design and animation.</p>

    <p>Arcminutes and arcseconds are traditional subdivisions of a degree, widely used in astronomy and geodesy. Milliarcseconds, microarcseconds, and nanoarcseconds extend this scale further for modern high-precision applications such as radio astronomy, optical interferometry, space navigation, and gravitational-wave detector alignment.</p>

    <h3>Why Include Nanoarcseconds and Smaller Scales</h3>
    <p>While most tools stop at arcseconds, cutting-edge instruments routinely measure angles at the microarcsecond and nanoarcsecond level. Including these units allows researchers and engineers to perform quick sanity checks or preliminary conversions without switching to specialized software. The tool's five-decimal display ensures these tiny values remain usable and comparable.</p>

    <h2>Radians as the Internal Base</h2>
    <p>Using radians internally avoids repeated conversions between incompatible scales and leverages JavaScript's high-precision representation of pi. Every unit has a fixed multiplication factor to reach radians, and the reverse division produces the target value. This method guarantees that going from one unit to another and back yields the original input within rounding limits.</p>

    <h2>Consistency Across Scales</h2>
    <p>Whether you enter a full turn or a fraction of a nanoarcsecond, the tool treats all inputs with the same precision and responsiveness. This uniformity makes it easy to explore relationships between large and small angles without worrying about different tools or manual factor calculations.</p>

    <p class="italic-note">Next we look at how this precision benefits astronomy and other high-accuracy fields.</p>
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

  .prose h1, .prose h2, .prose h3 {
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


  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>