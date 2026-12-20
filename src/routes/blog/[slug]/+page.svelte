<script>
  import { asset, resolve } from '$app/paths';

  let { data } = $props();
  const post = $derived(data.post);
</script>

<main id="main">
    <article class="post">
      <header class="post-head">
        <div class="container post-narrow">
          <p class="kicker">The Avenue Letter &middot; Merrow &amp; Lisle</p>
          <h1>{post.title}</h1>
          <p class="post-meta"><span>From Greenwich Avenue</span><span>{post.date}</span></p>
        </div>
      </header>

      <div class="container post-wide">
        <figure class="window post-lead">
          <img src="{asset('assets/' + post.cover)}" width="1200" height="800" alt="{post.alt}">
        </figure>
      </div>

      <div class="container post-narrow">
        <div class="post-body">
          <post.component />
        </div>

        <p class="post-back"><a class="link-arrow" href="{resolve('/blog/')}">Back to the Journal</a></p>
      </div>
    </article>
  </main>
