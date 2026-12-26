# PLL Recognition

[Start practicing](https://fallenapart.github.io/pll-recognition/)

Identify a 3×3 last-layer permutation from three sides (left, front, right) and the top by default. Choose one of 21 PLLs, check the feedback, and press Space or **Next case**. Use the arrow keys to inspect another angle. In **Practice settings → Side faces**, switch to a two-sided corner view or back to three sides without changing the case. In three-face mode, drag **Side angle** from 20° to 70° to preview the projection. Higher angles narrow the sides. The default is 45° and your browser remembers your selection when local storage is available. You can also fix the top color or hide the timer.

Cases are sampled uniformly excluding the last case. The viewing angle, color orientation and U adjustment vary independently. Skips count as misses. Average time covers correct answers only. Session statistics reset on reload.

## Development

Open `index.html` directly in a modern browser. All graphics, styles and logic are embedded. No dependencies or build step are needed. GitHub Pages serves the root of `gh-pages`. To publish changes, merge the tested version of `main` into `gh-pages`.

Each case encodes four triplets of upper-row stickers, read left to right on the front, right, back and left faces. Each digit indexes the sticker's home face in that order. Patterns were derived by tracking sticker destinations through solving algorithms from the [CubeSkills PLL reference](https://www.cubeskills.com/uploads/pdf/tutorials/pll-algorithms.pdf). A whole-cube color offset is immaterial because the trainer randomizes alignment.
