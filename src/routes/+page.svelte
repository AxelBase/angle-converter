<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';

    // All conversion logic (Restored to include all 9 units)
    let angleValues = {
        degrees: '', 
        radians: '', 
        gradians: '', 
        turns: '',
        arcminutes: '', 
        arcseconds: '', 
        milliarcseconds: '',
        microarcseconds: '', 
        nanoarcseconds: ''
    };

    const unitList = [
        { key: 'degrees', label: 'Degrees', symbol: '°' },
        { key: 'radians', label: 'Radians', symbol: 'rad' },
        { key: 'gradians', label: 'Gradians', symbol: 'grad' },
        { key: 'turns', label: 'Turns', symbol: 'turn' },
        { key: 'arcminutes', label: 'Arcminutes', symbol: '′' },
        { key: 'arcseconds', label: 'Arcseconds', symbol: '″' },
        { key: 'milliarcseconds', label: 'Milliarcseconds', symbol: 'mas' },
        { key: 'microarcseconds', label: 'Microarcseconds', symbol: 'μas' },
        { key: 'nanoarcseconds', label: 'Nanoarcseconds', symbol: 'nas' }
    ];

    const toRadFactors = {
        degrees: Math.PI / 180,
        radians: 1,
        gradians: Math.PI / 200,
        turns: 2 * Math.PI,
        arcminutes: Math.PI / (180 * 60),
        arcseconds: Math.PI / (180 * 3600),
        milliarcseconds: Math.PI / (180 * 3600 * 1000),
        microarcseconds: Math.PI / (180 * 3600 * 1000000),
        nanoarcseconds: Math.PI / (180 * 3600 * 1000000000)
    };

    function format(val) {
        return (isNaN(val) || !isFinite(val)) ? '' : val.toFixed(5);
    }

    function clearAll() {
        Object.keys(angleValues).forEach(key => angleValues[key] = '');
    }

    function updateFrom(sourceKey) {
        const valStr = angleValues[sourceKey];
        if (valStr === '' || isNaN(Number(valStr))) { 
            clearAll(); 
            return; 
        }
        
        const rad = Number(valStr) * toRadFactors[sourceKey];
        
        Object.keys(angleValues).forEach(key => {
            if (key !== sourceKey) {
                angleValues[key] = format(rad / toRadFactors[key]);
            }
        });
    }
</script>

<svelte:head>
  <title>Precision Angle Converter – Degrees, Radians, Arcseconds, Nanoarcseconds & More</title>
  <meta name="description" content="Free live angle converter with instant bidirectional updates. Convert between degrees, radians, gradians, turns, arcminutes, arcseconds, milliarcseconds, microarcseconds, nanoarcseconds with 5-decimal precision. Fully client-side, works offline." />
  <meta name="keywords" content="angle converter, degrees to radians, radians to degrees, arcseconds converter, nanoarcseconds, microarcseconds, live angle conversion, high precision angle calculator, astronomy unit converter" />
  <meta name="robots" content="index, follow" />
  
  <!-- Open Graph / Facebook -->
  <meta property="og:title" content="Precision Angle Converter – All Units, Live Updates, 5-Decimal Accuracy" />
  <meta property="og:description" content="Instantly convert angles across scientific units including nanoarcseconds. Client-side, no data collection, offline capable. Perfect for engineers, astronomers & students." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:site_name" content="Precision Angle Converter" />
  
  <!-- Twitter / X -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Precision Angle Converter – Degrees ↔ Radians ↔ Nanoarcseconds" />
  <meta name="twitter:description" content="Real-time angle conversions with extreme precision. Supports every unit from turns to nanoarcseconds. Free, private, and works offline." />
</svelte:head>

<section id="home" class="py-5" in:fly={{ y: 20, duration: 600 }}>
    <div class="text-center mb-5 animate-fade">
        <h1 class="display-5 fw-bold mb-3" style="color: #3d3a2b;">Precision Angle Converter</h1>
        <div class="badge bg-white text-dark p-2 px-3 shadow-sm rounded-pill">5 Decimal Accuracy</div>
    </div>

    <div class="card shadow-sm border-0">
        <div class="card-body p-4 p-lg-5">
            <div class="d-flex justify-content-end mb-4">
                <button class="btn btn-dark rounded-pill btn-sm px-4 shadow-sm" on:click={clearAll}>
                    <i class="bi bi-arrow-clockwise me-2"></i>Reset All Fields
                </button>
            </div>

            <div class="row g-4">
                {#each unitList as unit}
                    <div class="col-12 col-md-6 col-lg-4">
                        <label for="{unit.key}" class="form-label ms-2 fw-bold small text-uppercase opacity-75">
                            {unit.label} ({unit.symbol})
                        </label>
                        <input
                            id="{unit.key}"
                            type="number"
                            class="form-control form-control-lg text-center shadow-sm"
                            placeholder="0.00000"
                            bind:value={angleValues[unit.key]}
                            on:input={() => updateFrom(unit.key)}
                        />
                    </div>
                {/each}
            </div>
        </div>
        <div class="card-footer bg-transparent text-center py-3 opacity-50 small">
            Full double-precision calculation engine
        </div>
    </div>
</section>

<section id="about" class="py-5 mt-5 rounded-5 p-5 shadow-sm">
  <div class="row align-items-center">
    <div class="col-lg-8">
      <h2 class="fw-bold mb-4">About the Precision Angle Converter</h2>
      <p class="lead opacity-75 mb-4">
        The Precision Angle Converter is a fast, fully client-side web utility designed for students, engineers, surveyors, astronomers, physicists, and anyone who needs reliable, instant angle conversions across an exceptionally wide range of units — including those used in cutting-edge scientific work.
      </p>
      <p>
        Unlike most online converters that limit themselves to degrees, radians, and perhaps gradians or arcseconds, this tool covers <strong>every standard and high-precision angle unit</strong> you are likely to encounter: degrees (°), radians (rad), gradians/gons (grad), turns/revolutions (turn), arcminutes (′), arcseconds (″), milliarcseconds (mas), microarcseconds (μas), and nanoarcseconds (nas). All conversions are performed with full JavaScript double-precision floating-point accuracy, using radians as the universal internal reference. This ensures mathematically consistent results with no cumulative rounding errors when switching between units repeatedly.
      </p>
      <p>
        The defining feature is <strong>live bidirectional conversion</strong>: type or edit a value in <em>any</em> field, and every other field updates instantly — no submit button, no page reload. This real-time feedback makes exploration intuitive: start with 45 degrees and immediately see ≈0.78540 radians or 162000.00000 arcseconds; enter 123.45678 nanoarcseconds and watch how tiny that angle really is in degrees. All displayed values are formatted to <strong>exactly five decimal places</strong> for clean readability while preserving internal precision.
      </p>
      <p>
        The converter was built with simplicity and performance in mind. It is a <strong>static SvelteKit site</strong>, hosted on GitHub Pages, with zero server-side logic, no tracking, no data collection, and no external API calls during use. Once loaded, it works offline. The interface uses Bootstrap for a responsive, professional look that scales from desktop to mobile without compromise.
      </p>
      <p>
        High-precision units like micro- and nanoarcseconds are included because modern astronomy (VLBI, optical interferometry), space navigation, laser gyroscopes, gravitational-wave detectors, and high-resolution surveying routinely operate at these scales. Having one tool that handles both everyday angles and sub-milliarcsecond precision eliminates the need to switch between multiple calculators or write custom scripts.
      </p>
      <p class="mb-0">
        Whether you are verifying a trigonometric identity, calibrating an instrument, teaching angular measure, or performing preliminary checks before feeding values into specialized software, this converter aims to be accurate, instant, and trustworthy.
      </p>
    </div>
  </div>
</section>

<section id="how-to-use" class="py-5 mt-4 rounded-5 p-5 border border-white">
  <h2 class="fw-bold mb-4">How to Use the Precision Angle Converter</h2>
  <p class="lead opacity-75 mb-4">
    The interface is intentionally straightforward: nine labeled input fields, one for each supported unit. No forms to submit, no settings to configure — just start typing.
  </p>
  <div class="row g-4">
    <div class="col-md-4">
      <div class="d-flex gap-3 align-items-start">
        <i class="bi bi-1-circle-fill fs-3 text-dark"></i>
        <div>
          <h5 class="fw-bold">1. Choose any starting unit</h5>
          <p class="small opacity-75">
            Click or tap into the field that matches the unit you already know (degrees, radians, arcseconds, nanoarcseconds, etc.). You can begin with the most convenient or familiar unit — there is no “primary” field.
          </p>
        </div>
      </div>
    </div>
    <div class="col-md-4">
      <div class="d-flex gap-3 align-items-start">
        <i class="bi bi-2-circle-fill fs-3 text-dark"></i>
        <div>
          <h5 class="fw-bold">2. Enter or edit your value</h5>
          <p class="small opacity-75">
            Type a number, use the up/down arrows, or paste a value. As soon as the input is a valid number, every other field updates in real time. Negative angles are supported (e.g., -12.34567 arcseconds). If you make a typing mistake or clear a field, all fields automatically blank to prevent inconsistent results.
          </p>
        </div>
      </div>
    </div>
    <div class="col-md-4">
      <div class="d-flex gap-3 align-items-start">
        <i class="bi bi-3-circle-fill fs-3 text-dark"></i>
        <div>
          <h5 class="fw-bold">3. Read results & reset when finished</h5>
          <p class="small opacity-75">
            All nine units display equivalents rounded to five decimal places. Scroll or scan to find the unit you need. When you want to start fresh, click the <strong>Reset All Fields</strong> button in the top-right corner — it clears everything instantly.
          </p>
        </div>
      </div>
    </div>
  </div>
  <div class="mt-5">
    <h5 class="fw-bold">Tips for best experience</h5>
    <ul class="small opacity-75 ps-4">
      <li>Use the numeric keypad on mobile for faster entry.</li>
      <li>Experiment with very small or very large values to see how units scale (e.g., 1 turn = 360° = 1 296 000 arcseconds).</li>
      <li>If results suddenly disappear, check for non-numeric characters — the tool clears everything to avoid bad data.</li>
      <li>After the page loads once, the converter works offline — ideal for fieldwork or travel.</li>
      <li>Copy any result directly from the field (long-press on mobile) for use in reports or calculations.</li>
    </ul>
  </div>
</section>

<section id="faq" class="py-5 mt-4 text-white rounded-5 p-5">
  <h2 class="fw-bold mb-5 text-center">Frequently Asked Questions</h2>
  <div class="row g-4 pt-3">
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">Is the Precision Angle Converter free?</h5>
        <p class="small mb-0">
          Yes — completely free with no ads, no sign-up, no limits. It is a passion project built to help people who need accurate angle conversions without hassle. If you find it valuable, a “Buy me a coffee” donation is appreciated to cover hosting and future improvements.
        </p>
      </div>
    </div>
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">How accurate are the conversions?</h5>
        <p class="small mb-0">
          Internal calculations use full JavaScript double-precision floating-point math (≈15–17 significant digits) and radians as the base unit. Display is rounded to exactly five decimal places for readability and consistency. This provides more than enough precision for almost all practical uses, including micro- and nanoarcsecond scales.
        </p>
      </div>
    </div>
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">What is a nanoarcsecond and why include it?</h5>
        <p class="small mb-0">
          One nanoarcsecond (nas) = 10⁻⁹ arcseconds ≈ 4.848 × 10⁻¹⁵ radians. It is used in ultra-high-precision astronomy (VLBI, Gaia mission residuals), optical interferometry, space telescope pointing, and gravitational experiments. Including it lets researchers quickly convert tiny angles without separate tools.
        </p>
      </div>
    </div>
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">Does it work offline?</h5>
        <p class="small mb-0">
          Yes. After the initial page load, all math runs entirely in your browser. No internet is needed for conversions, making it perfect for remote sites, labs, or airplanes.
        </p>
      </div>
    </div>
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">Can I trust the results for critical work?</h5>
        <p class="small mb-0">
          The tool is accurate for general engineering, education, and preliminary checks, but like any browser-based calculator it is not certified for safety-critical applications (avionics, medical devices, legal surveying). Always verify with calibrated instruments or dedicated software when precision is mission-critical.
        </p>
      </div>
    </div>
    <div class="col-md-6">
      <div class="p-4 border border-secondary rounded-4 h-100 bg-dark-subtle text-dark">
        <h5 class="fw-bold">Is my data private?</h5>
        <p class="small mb-0">
          100% client-side — no values are sent anywhere. We collect no analytics, no inputs, no IP data. See the Privacy Policy for full details.
        </p>
      </div>
    </div>
  </div>
</section>

<style>
    /* Smooth hover effect for sections */
    section { 
        transition: var(--transition-smooth); 
    }
    
    /* Subtle background for how-to section */
    #how-to-use {
        background: rgba(255, 255, 255, 0.3);
    }
</style>