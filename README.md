# Telugu AI — hub page

One page gathering the five Telugu apps, at
https://telugu.socialnews.xyz. Static files only — no container, no
database, no API key.

## The five apps

| App | What it does |
|---|---|
| [Sanatana Dharma](https://sanatana.socialnews.xyz) | Ask the 1916 textbook; answers cite the exact page |
| [Vemana](https://vemana.socialnews.xyz) | Ask about Vemana's 572 poems, with meanings and poem numbers |
| [Agama](https://agama.socialnews.xyz) | Ask the Kirana Agama; answers cite part and page |
| [Poems](https://poems.socialnews.xyz) | A 278M model finishes a poem from its first line, Vemana-style |
| [Songs](https://songs.socialnews.xyz) | A 278M model finishes a song from its first line, in film-song form |

## What is in this repo

| File | What it does |
|---|---|
| `index.html` | The hub page: five cards, each linking out to its app |
| `assets/style.css` | Same paper/maroon visual language as the poem and song sites |

## Deploy on the Plesk box

1. Create a Plesk subdomain `telugu.socialnews.xyz` with docroot
   `/var/www/vhosts/socialnews.xyz/telugu.socialnews.xyz/`.
2. Copy `index.html` and `assets/` into the docroot. No build step.
3. Set `ModPagespeed off` in the subdomain's Additional Apache
   directives (mod_pagespeed returns empty pages on these app
   subdomains — same fix as poems.socialnews.xyz and
   songs.socialnews.xyz).
4. Verify in a browser: all five cards link out to their apps.
