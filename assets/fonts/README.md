# YOYOYO font test

This prototype currently uses Google Fonts:

https://fonts.google.com/specimen/Zen+Old+Mincho

Current font family:

- `Zen Old Mincho`

Zen Old Mincho is distributed under the SIL Open Font License. If YOYOYO later
switches back to Morisawa A1明朝, use Morisawa Fonts Webフォント and the CSS code
issued by Morisawa. Do not convert the desktop font into web font files.

To test a licensed self-hosted font later, place the `.woff2` file in this
folder and replace the `@import` at the top of `styles.css` with:

```css
@font-face {
  font-family: "Brand Mincho";
  src: url("./assets/fonts/YOUR_FONT_FILE.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

Then update `--font-mincho` in `styles.css`.
