<script>
  import { asset, resolve } from '$app/paths';
  import { page } from '$app/state';
  import { site } from '#lib/site.js';

  let { children } = $props();
</script>

<svelte:head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{page.data.title}</title>
<meta name="description" content="{page.data.description}">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Albert+Sans:wght@400;500;600&family=Marcellus&family=Newsreader:ital,opsz,wght@1,6..72,300;1,6..72,400&display=swap" rel="stylesheet">

<link rel="stylesheet" href="{asset('assets/css/styles.css')}">
<script src="{asset('assets/js/main.js')}" defer></script>
</svelte:head>

<a class="skip" href="#main">Skip to content</a>

  <header class="site-header">
    <div class="container header-inner">
      <a class="logo" href="{resolve('/')}" aria-label="Merrow and Lisle, home">
        <svg class="logo-mark" viewBox="0 0 40 40" aria-hidden="true" fill="none" stroke="currentColor"><rect x="1.5" y="1.5" width="37" height="37" stroke-width="3"/><path d="M20 3v34M3 14h34M11.5 3v11M28.5 3v11" stroke-width="1.5"/></svg>
        <span class="logo-word">Merrow &amp; Lisle<small>Private Real Estate</small></span>
      </a>
      <button class="menu-toggle" type="button" aria-expanded="false" aria-controls="site-nav">Menu <span class="menu-bars" aria-hidden="true"></span></button>
      <nav class="site-nav" id="site-nav" aria-label="Main">
        <ul>
          <li><a href="{resolve('/')}" aria-current={page.route.id === '/' ? 'page' : undefined}>Home</a></li>
          <li><a href="{resolve('/')}#listings">Listings</a></li>
          <li><a href="{resolve('/pricing/')}" aria-current={page.route.id === '/pricing' ? 'page' : undefined}>Fees</a></li>
          <li><a href="{resolve('/about/')}" aria-current={page.route.id === '/about' ? 'page' : undefined}>About</a></li>
          <li><a href="{resolve('/blog/')}" aria-current={['/blog', '/blog/page/[number]'].includes(page.route.id) ? 'page' : undefined}>Journal</a></li>
          <li><a href="{resolve('/contact/')}" aria-current={page.route.id === '/contact' ? 'page' : undefined}>Contact</a></li>
          <li class="nav-cta-mobile"><a class="btn btn-primary" href="{resolve('/contact/')}">Private valuation</a></li>
        </ul>
      </nav>
      <a class="btn btn-primary header-cta" href="{resolve('/contact/')}">Private valuation</a>
    </div>
  </header>
{@render children()}
<footer class="site-footer">
    <div class="container">
      <div class="footer-grid">
        <div>
          <a class="logo" href="{resolve('/')}" aria-label="Merrow and Lisle, home">
            <svg class="logo-mark" viewBox="0 0 40 40" aria-hidden="true" fill="none" stroke="currentColor"><rect x="1.5" y="1.5" width="37" height="37" stroke-width="3"/><path d="M20 3v34M3 14h34M11.5 3v11M28.5 3v11" stroke-width="1.5"/></svg>
            <span class="logo-word">Merrow &amp; Lisle<small>Private Real Estate</small></span>
          </a>
          <p class="footer-blurb">A private brokerage for remarkable houses in Greenwich, Darien and Westport since 1998. Fewer listings, plainer fees.</p>
        </div>
        <div class="footer-col">
          <h2>Site</h2>
          <ul>
            <li><a href="{resolve('/')}">Home</a></li>
            <li><a href="{resolve('/')}#listings">Listings</a></li>
            <li><a href="{resolve('/pricing/')}">Fees</a></li>
            <li><a href="{resolve('/about/')}">About</a></li>
            <li><a href="{resolve('/blog/')}">Journal</a></li>
            <li><a href="{resolve('/contact/')}">Contact</a></li>
          </ul>
        </div>
        <div class="footer-col">
          <h2>Services</h2>
          <ul>
            <li><a href="{resolve('/')}#services">Seller representation</a></li>
            <li><a href="{resolve('/')}#services">Private treaty</a></li>
            <li><a href="{resolve('/')}#services">Buyer search</a></li>
            <li><a href="{resolve('/contact/')}">Private valuation</a></li>
          </ul>
        </div>
        <div class="footer-col">
          <h2>Contact</h2>
          <ul>
            <li><a href="mailto:support@dreamr.design">support@dreamr.design</a></li>
            <li><a href="tel:+12035550148">(203) 555 0148</a></li>
            <li>214 Greenwich Avenue</li>
            <li>9 Church Lane, Westport</li>
          </ul>
        </div>
      </div>
      <div class="footer-base">
        <p>&copy; {new Date().getFullYear()} Merrow &amp; Lisle Private Real Estate LLC. A fictional brokerage.</p>
        <p>Licensed real estate broker in Connecticut and New York. Equal Housing Opportunity.</p>
      </div>
      <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
    </div>
  </footer>
{#if site.chatsy_agent_id}
<script src="https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js" data-agent-id="{site.chatsy_agent_id}" data-button-background-color="#2a1822" data-button-text-color="#FFFFFF"></script>
{/if}
{#if site.slapform_form_id}
<script src="https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js" defer></script>
{/if}
