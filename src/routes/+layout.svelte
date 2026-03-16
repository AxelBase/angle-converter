<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top shadow-sm">
    <nav class="container d-flex justify-content-between align-items-center py-2">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
                <span class="brand-text">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button class="bmac-trigger" on:click={toggleDropdown}>
                    <i class="bi bi-cup-hot-fill"></i>
                    <span>Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="bmac-dropdown" transition:fly={{ y: -10, duration: 300 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$3</span> <span>Coffee</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$5</span> <span>Double</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amount">$10</span> <span>Fuel</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
                            Own Amount
                        </a>
            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              Buy via Crypto
            </a>


                    </div>
                {/if}
            </div>
        </div>

        <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
            <li><a class="nav-link-fancy" href="{base}/">Home</a></li>
            <li><a class="nav-link-fancy" href="{base}/#about">About</a></li>
            <li><a class="nav-link-fancy" href="{base}/#how-to-use">How to use</a></li>
            <li><a class="nav-link-fancy" href="{base}/#faq">FAQ</a></li>
            <li><a class="nav-link-fancy" href="{base}/blog">Blog</a></li>
        </ul>
    </nav>
</header>

<main class="container py-4">
    <slot />
</main>

<footer class="releative py-3">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
        <p class="m-0 opacity-75">© {currentYear} AxelBase Angle Converter</p>
        <div class="d-flex gap-4">
            <a href="{base}/privacy" class="footer-link">Privacy</a>
            <a href="{base}/terms" class="footer-link">Terms</a>
        </div>
    </div>
</footer>

<style>
    .custom-navbar {
        background: rgba(234, 230, 202, 0.85);
        backdrop-filter: blur(15px);
        border-bottom: 1px solid rgba(0,0,0,0.05);
        z-index: 1050;
    }

    .logo-img { height: 35px; transition: transform 0.3s ease; }
    .logo-img:hover { transform: rotate(15deg) scale(1.1); }

    .brand-text {
        font-weight: 700;
        font-size: 1.4rem;
        color: #3d3a2b;
        letter-spacing: -0.5px;
    }

    .nav-link-fancy {
        color: #555;
        font-weight: 600;
        text-decoration: none;
        padding: 5px 12px;
        border-radius: 12px;
        transition: all 0.3s ease;
    }

    .nav-link-fancy:hover {
        background: #fff;
        color: #000;
        box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    }

    .bmac-trigger {
        background: #3d3a2b;
        color: #fff;
        border: none;
        padding: 8px 18px;
        border-radius: 50px;
        font-weight: 600;
        font-size: 0.85rem;
        display: flex;
        align-items: center;
        gap: 8px;
        transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    .bmac-trigger:hover {
        transform: scale(1.05);
        box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }

    .bmac-dropdown {
        position: absolute;
        top: 120%;
        left: 0;
        width: 180px;
        background: white;
        border-radius: 20px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        padding: 10px;
        z-index: 2000;
    }

    .bmac-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 10px 15px;
        color: #333;
        text-decoration: none;
        border-radius: 12px;
        font-size: 0.9rem;
    }

    .bmac-dropdown a:hover { background: #f8f9fa; }
    .amount { font-weight: 700; color: #6d6a5b; }

    footer {
        background: rgba(234, 230, 202, 0.95);
        border-top: 1px solid rgba(0,0,0,0.05);
        font-size: 0.85rem;
    }

    .footer-link {
        color: #3d3a2b;
        text-decoration: none;
        font-weight: 600;
    }
</style>