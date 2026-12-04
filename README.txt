Bee Explorer textured prototype

Run: python -m http.server 8000
Open: http://localhost:8000

The website loads Bee_compatible.glb. The original GLB used the legacy KHR_materials_pbrSpecularGlossiness material extension. The compatible copy maps the embedded diffuse texture to the standard glTF base-colour texture slot. Embedded image data and animation clips are retained. Bee_original.glb is included for reference.
