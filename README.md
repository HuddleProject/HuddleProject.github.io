# Huddle project page

Static site (no build step) for *Grounded Deliberations Help Multi-Robot Teams Collaborate on High-Stakes Tasks*.

- `index.html`: the page. arXiv: https://arxiv.org/pdf/2611.39127 (button and BibTeX).
- `static/css/style.css`, `static/js/main.js`: dark theme by default, light/dark toggle, sticky section sidebar.
- `static/videos/kitchen_demo.mp4` (main teaser) and `static/videos/hospital_demo.mp4`: the demo videos, stacked in the hero.
  The kitchen video is built in Main_Code/rebuttal/demo_video/kitchen/ (render_kitchen_demo.py + compose_kitchen.py).
- `static/images/*`: figures cropped from the arXiv PDF at 450 dpi (environments + information_chains = Fig. 2, huddle_protocol = Fig. 5, results_accuracy / results_failures = Fig. 6).

Preview locally: `python -m http.server 8000` in this folder, then open http://localhost:8000.

Deploy: push this folder to a GitHub repo and enable Pages (Settings -> Pages -> Deploy from branch -> main, / root).
