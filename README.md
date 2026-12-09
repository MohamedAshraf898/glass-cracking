# Facet — "Designed in glass"

A one-screen WebGL hero for a fictional real-time material studio. A dark website shattered into thick smoked-glass shards floating on black; the content is printed on the shards.

- The slab tilts toward the cursor; the shard under the pointer lifts, tips, gains an iridescent sheen and glows lavender.
- The cut lines slowly breathe and push away from the cursor.
- **Read paper →** shatters the page into a five-terms definitions view; **← Back** reassembles it.
- Reduced motion / no WebGL falls back to a static HTML version (force it with `?static`).

Plain HTML/CSS/JS, three.js 0.169.0 from jsDelivr, Inter from Google Fonts. No build step, no images.

## Run

Serve the folder over HTTP (ES modules need it):

```bash
python3 -m http.server 5510
```

Then open http://localhost:5510.
