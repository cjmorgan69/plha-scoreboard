# vendor/

Copies of the outside libraries the scoreboard uses, so the page loads from
GitHub Pages alone and never breaks because another website is slow or down.

| File | Package | Licence |
| --- | --- | --- |
| `tailwind.css` | built with tailwindcss 3.4.17 from `index.html` | MIT |
| `confetti-1.9.3.js` | canvas-confetti 1.9.3 | ISC |
| `peerjs-1.5.4.min.js` | peerjs 1.5.4 | MIT |
| `supabase-js-2.120.0.js` | @supabase/supabase-js 2.120.0 (UMD build) | MIT |
| `qrcode-generator-1.4.4.js` | qrcode-generator 1.4.4 | MIT |

## After adding or changing Tailwind classes in index.html

`tailwind.css` only contains the classes the page used when it was built.
Rebuild it from the repository folder:

```
npx tailwindcss@3.4.17 -c tailwind.config.js -i vendor/tailwind.input.css -o vendor/tailwind.css --minify
```
