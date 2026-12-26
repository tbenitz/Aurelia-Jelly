# AURELIA — Beneath the Blue

A real-time, full-screen ocean journey. Follow a moon jelly beneath the waves, descend through a reef and kelp forest, and watch bioluminescent animals take over as the daylight disappears.

## Open Aurelia

Download the repository, extract it, and open [index.html](index.html) in a modern browser with WebGL 2 and graphics acceleration enabled. All code, geometry generators, shaders and sound synthesis are in the HTML file. There are no external downloads, API keys, accounts or build steps.

For static hosting, serve the repository root. GitHub Pages can use the root of the `main` branch.

## Take a dive

On first launch the camera follows a moon jelly at 3 m. The default journey takes 30 minutes of simulation time to descend to 10,950 m. It ascends and repeats. You can set a descent from 5 minutes to 6 hours, change the speed in either direction and weight individual habitats.

- Choose **Sunlit surface** in the bottom bar to visit a habitat, hold at a depth, resume the journey or edit the route. The label follows the current habitat.
- Select the **species name** to follow another organism. A heart marks a favorite. Natural mode travels to suitable water when needed. Artistic lighting lets you take a chosen species outside its usual depth range.
- Select the **depth readout** to enter a depth in meters or scrub through the water column.
- Select **Follow** to change the camera. A manual choice disables automatic shot changes. Re-enable them under **Settings → Camera settings**.
- Use **Sound & music** to enable the synthesized ocean or select local music. Playlist storage is optional.
- The **camera icon** exports the rendered scene without controls. **Settings → Graphics → Save a 4K photograph** renders one 3840 × 2160 frame, then restores the previous display size.

| Input | Action |
| --- | --- |
| Drag | Orbit the animal or look around in Free swim |
| Scroll or pinch | Zoom |
| Click a nearby individual animal | Track that swimmer |
| W A S D | Enter Free swim and move |
| Q / E | Descend / rise within the scene |
| Shift | Swim faster |
| R or Return to jellyfish | Resume following |
| Space | Play or pause |
| H / F | Hide controls / toggle fullscreen |

Touch swimming buttons appear in Free swim. Moving the pointer or touching the ocean restores hidden controls.

## Graphics and storage

Start with **Chromebook Balanced**. If motion is uneven, try **Chromebook Eco** and leave adaptive resolution on. The graphics panel shows the active backend, actual pixel dimensions, frame rate and school size. Fixed 4K and Experimental modes can be demanding.

- WebGL 2 renders the scene. When available, WebGPU compute bins schooling fish into spatial cells and updates their motion in parallel. The WebGL 2 fallback uses a rasterized cell map and transform feedback.
- A deforming outer bell, inner membrane, tissue layers, radial canals, ruffled oral arms and constrained Verlet strands form the tracked jellyfish. Comb jellies use separate lobed or ribbon geometry and animated diffraction patterns.
- Seeded patches stream around the viewer. A worker builds indexed meshes, the renderer batches instances and distant models are evicted. A procedural catalog covers 22 selectable gelatinous forms, 80 other animal types and 20 coral and reef growth forms.
- IndexedDB stores preferences, favorites and journey state. The optional playlist uses the origin-private file system where available. Browser privacy settings and local-file origins can limit persistence. Settings and tracks stay on the device.

## Scope

This is an artistic simulation. Many organisms share a parametric body plan, with differences in proportions, markings and motion. The deep-water forms, depth envelopes and compressed travel distances are illustrative. Lighting, refraction, contact shadows, currents and collisions use real-time approximations. Some overlap between animals, strands and scenery can occur. Continuous 4K performance depends on hardware.

