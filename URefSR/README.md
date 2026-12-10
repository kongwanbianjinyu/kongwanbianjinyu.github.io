# Use What Helps, Ignore What Doesn't: Utility-Aware One-Step Diffusion for Reference-Based Super-Resolution

Project page for **URefSR** by Jiachen Jiang, Tianyu Ding, Jinxin Zhou, Huminhao Zhu, Zhao-Yang Wang, Junhua Liu, Zhihui Zhu and Luming Liang.

- Project page: https://kongwanbianjinyu.github.io/URefSR/
- Paper: https://arxiv.org/abs/2612.01952

## Editing the page

Plain HTML, CSS and JavaScript with no build step, same layout as the CART / Cat-AIR page:

- `index.html` holds all content, including the result tables.
- `static/css/style.css` is the stylesheet (blue: relevant references, rose: irrelevant references, purple: URefSR).
- `static/js/main.js` drives the result tabs, the before/after comparison and the BibTeX copy button.
- `static/images/` holds the paper figures; `static/images/compare/` has the per-method panels (cropped from Fig. 5) used by the comparison slider.

To preview locally, run `python3 -m http.server` in this folder and open http://localhost:8000.
