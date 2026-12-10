# World Action Models Are Strong Semi-Supervised Imitation Learners

Project page for the paper by Jiachen Jiang, Zheda Mai, Huminhao Zhu, Yifei Yao and Zhihui Zhu.

- Project page: https://kongwanbianjinyu.github.io/WAM-SSIL/
- Paper: https://arxiv.org/abs/2612.02020
- Code: https://github.com/kongwanbianjinyu/WAM-SSIL

## Editing the page

Plain HTML, CSS and JavaScript with no build step, same layout as the CART / Cat-AIR page:

- `index.html` holds all content. The charts are HTML bars whose widths are set inline (`style="--w:60.5%"`), so a number and its bar are edited together.
- `static/css/style.css` is the stylesheet. Teal (`--video`) marks video / future prediction, rust (`--action`) marks actions / the readout.
- `static/js/main.js` drives the result tabs, the BibTeX copy button and the nav highlight.
- `static/images/` holds the favicon. Put paper figures here if you add them.

To preview locally, run `python3 -m http.server` in this folder and open http://localhost:8000.
