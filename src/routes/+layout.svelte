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

<header class="custom-navbar sticky-top shadow-sm bg-white">
  <nav class="container d-flex justify-content-between align-items-center py-3">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none hover-scale">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 40px;" class="me-2" />
        <span class="brand-name">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2"
          on:click={toggleDropdown}
        >
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" /></svg>
          <span class="d-none d-sm-inline">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>One Coffee</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>Two Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>Three Coffees</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
              Own Amount
            </a>

            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              Buy via Crypto (Bitcoin)
            </a>


          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex m-0 list-unstyled gap-4">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main class="flex-grow-1">
  <slot />
</main>

<footer class="footer py-4 mt-auto">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0 opacity-75">© {currentYear} AxelBase Yards to Meters Converter</p>
    <div class="d-flex gap-4 mt-3 mt-md-0">
      <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .brand-name {
    font-weight: 700;
    font-size: 1.5rem;
    color: var(--brand-violet);
  }

  .hover-scale { transition: var(--transition-smooth); }
  .hover-scale:hover { transform: scale(1.05); }

  .bmac-button {
    background: var(--brand-violet);
    border-radius: 50px;
    font-weight: 600;
    transition: var(--transition-smooth);
  }
  .bmac-button:hover {
    background: var(--brand-violet-hover);
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(146, 78, 125, 0.3);
  }

  .bmac-dropdown {
    position: absolute;
    top: 120%;
    left: 0;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 35px rgba(0,0,0,0.1);
    border: 1px solid var(--brand-violet-light);
    overflow: hidden;
    z-index: 1000;
  }

  .bmac-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--text-main);
    text-decoration: none;
    transition: background 0.2s;
  }

  .bmac-dropdown a:hover {
    background: var(--brand-violet-light);
    color: var(--brand-violet);
  }

  .amount { font-weight: 700; color: var(--brand-violet); }

  .custom-amount {
    border-top: 1px solid #eee;
    font-weight: 600;
    justify-content: center !important;
  }

  .nav-link-custom {
    text-decoration: none;
    color: #555;
    font-weight: 600;
    transition: var(--transition-smooth);
    position: relative;
  }

  .nav-link-custom:hover {
    color: var(--brand-violet);
  }

  .footer {
    background: #fff;
    border-top: 1px solid #eee;
    font-size: 0.9rem;
  }

  .footer-link {
    color: var(--text-main);
    text-decoration: none;
    opacity: 0.7;
    transition: 0.2s;
  }

  .footer-link:hover {
    opacity: 1;
    color: var(--brand-violet);
  }
</style>