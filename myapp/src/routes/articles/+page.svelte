<script>
	let { data } = $props();
</script>

<h1>Svelte and Strapi Integration</h1><div>
{#each data.articles as article}
  <h2>{article.title}</h2>
  <p>{article.description}</p>
{/each}
</div>