# 🏗️ Bouw

Dit project wordt gebouwd in het framework Sveltekit. De content komt ui het CMS Prismicio.

## Connectie met Prismicio

```js
// src/lib/prismicio.js %

import * as prismic from '@prismicio/client'
const repoName = 'https://fdnd-s13-l1.cdn.prismic.io/api/v2'
export const client = prismic.createClient(repoName)
```

## Data fetch op de server

```js
// src/routes/+page.server.js %

import { client } from '$lib/prismicio';

export const prerender = true;

/** @type {import('./$types').PageServerLoad} */
export async function load() {	
  const { data } = await client.getSingle('main')

  if (data) {
    return { page: data }
  }

  throw error(404, 'Not found')
}
```

## Bestand waarin alles samen komt

```html
<!-- src/routes/+page.svelte % -->

<script>
  import * as prismic from '@prismicio/client'

  export let data
  const { page } = data
</script>

<article class="newspaper">
  <h1>{@html prismic.asHTML(page.title)}</h1>
  <div class="introduction">
    {@html prismic.asHTML(page.introduction)}

    <img src="{ page.github.url }.png" alt="Luuk Brauckmann">
  </div>
  <div>{@html prismic.asHTML(page.story)}</div>
</article>
```

## Dynamic lang

```html
<!-- src/app.html -->

<html lang="%lang%">
```

```js
// src/hooks.server.js

/** @type {import('@sveltejs/kit').Handle} */
export function handle({ event, resolve }) {
  return resolve(event, {
    transformPageChunk: ({ html }) => html.replace('%lang%', 'nl')
  });
}
```