# free-tools-blade (Laravel package)

A landing page for free image tools.

- [ ] `composer require` this package (or add it as a path repository).
- [ ] Set `FACESEEK_REF` in `.env`.
- [ ] Use the directive in a Blade view.

```bash
# resources/views/example.blade.php shows both directives
```

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

No GPU, no install: try the hosted Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

MIT.
