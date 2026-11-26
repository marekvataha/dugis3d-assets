# Dugi's 3D hero (build output)

Static files for the 3D hero on the Products page, served through jsDelivr:

- `dugis3d.min.js` (ES module; loads three.js 0.170 from jsDelivr)
- `tex/` textures and lighting map

Embed (Webflow HTML Embed):

```html
<div class="dugis3d_component" data-dugis3d></div>
<script>window.DUGIS3D_CONFIG = { tex: { base: 'https://cdn.jsdelivr.net/gh/<owner>/dugis3d-assets@v1.0.0/tex/' } };</script>
<script type="module" src="https://cdn.jsdelivr.net/gh/<owner>/dugis3d-assets@v1.0.0/dugis3d.min.js"></script>
```

Source code lives in the project files (Build/code); this repo holds only the built files.
