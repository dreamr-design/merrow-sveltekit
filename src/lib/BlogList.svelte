<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
</script>

<main id="main">
    <section class="page-hero">
      <div class="container page-hero-grid">
        <div>
          <p class="kicker">Journal</p>
          <h1>The Avenue Letter, <span class="accent">from six principals.</span></h1>
        </div>
        <p class="lead">Notes on selling, buying and keeping remarkable houses on the Gold Coast, written at our desks on Greenwich Avenue and Church Lane. One letter every six weeks or so, never a market forecast.</p>
      </div>
    </section>

    <section class="section" aria-labelledby="letters-title">
      <div class="container">
        <h2 id="letters-title" class="sr-only">Latest letters</h2>
        <div class="post-list">
          {#each data.posts as post}
            <article class="post-card">
              <figure class="post-card-photo">
                <img src="{asset('assets/' + post.cover)}" width="1200" height="800" loading="lazy" alt="{post.alt}">
                <span class="plate">Letter</span>
              </figure>
              <div class="post-card-body">
                <p class="dossier-place">From Greenwich Avenue</p>
                <h3><a href="{resolve(post.url)}">{post.title}</a></h3>
                <p class="post-card-excerpt">{post.description}</p>
                <p class="post-card-by"><span>Merrow &amp; Lisle</span><span class="post-date">{post.date}</span></p>
              </div>
            </article>
          {/each}
        </div>

        <nav class="pagination" aria-label="Blog pages">
          {#if data.paginator.prev}<a class="pagination-step" href="{resolve(data.paginator.prev)}">&larr; Newer letters</a>{/if}
          {#if data.paginator.next}<a class="pagination-step pagination-older" href="{resolve(data.paginator.next)}">Older letters &rarr;</a>{/if}
        </nav>
      </div>
    </section>
  </main>
