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