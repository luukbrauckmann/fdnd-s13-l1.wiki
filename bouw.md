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

```bash
// src/routes/+page.server.js %
```

![image](https://github.com/luukbrauckmann/fdnd-s13-l1/assets/47314813/4a00d39f-c381-4edb-bcfa-894bb9fe9daf)
