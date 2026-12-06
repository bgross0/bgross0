# Probe page

Each probe says what "works" looks like. Report the numbers that work, fail, or do something odd.

## 1. Can a link open a closed dropdown?

Click each link. **Works** if the closed block below opens by itself and the page jumps to it.

[1a: jump to a heading inside the closed block](#probe-one-heading) · <a href="#p1b">1b: jump to a named anchor inside it</a> · <a href="#user-content-p1b">1c: same, with GitHub's prefix</a>

<details>
<summary>Closed block (do not click this; click the links above)</summary>

### Probe one heading

<a name="p1b"></a>If you can read this without having clicked the arrow, probe 1 works.

</details>

## 2. Diagram clicks

**Works** if clicking a box goes somewhere. Also note whether the boxes are colored and whether the pink one pulses.

```mermaid
%%{init: {"themeCSS": ".node rect { stroke-width: 3px; } #P rect { fill: #bf3989; animation: pulse 1s infinite alternate; } @keyframes pulse { to { opacity: .3; } }"} }%%
flowchart LR
  A[2a: opens github.com/bgross0] --> B[2b: jumps to probe 1]
  B --> P[2c: am I pink and pulsing?]
  click A "https://github.com/bgross0" "tooltip text"
  click B href "#1-can-a-link-open-a-closed-dropdown"
  style A fill:#0969da,color:#fff
```

## 3. Math as a drawing tool

One line per probe. **Works** if you see the thing described, not red error text or raw code.

3a, colored blocks: $\color{red}{\blacksquare}\color{green}{\blacksquare}\color{blue}{\blacksquare}$

3b, a solid orange bar: $\color{orange}{\rule{120px}{16px}}$

3c, text on a colored box: $\colorbox{yellow}{\text{boxed}}$ and $\bbox[#bf3989,6px]{\color{white}{\text{bbox}}}$

3d, a clickable link: $\href{https://github.com/bgross0}{\text{math link}}$

3e, raw styling: $\style{color:#1a7f37;font-size:200%}{\text{styled}}$ and $\class{anything}{\text{classed}}$

3f, a tooltip on hover: $\texttip{\text{hover me}}{\text{tooltip}}$ and $\toggle{\text{click me (toggle 1)}}{\text{toggle 2}}\endtoggle$

## 4. Map clicks, stripped to the minimum

**Works** if clicking the pin opens a small window. 4a has plain text, 4b has bold text and a line break.

4a:

```geojson
{"type":"FeatureCollection","features":[{"type":"Feature","properties":{"App":"plain text"},"geometry":{"type":"Point","coordinates":[-40,20]}}]}
```

4b:

```geojson
{"type":"FeatureCollection","features":[{"type":"Feature","properties":{"Terminal":"<b>$ whoami</b><br>guest"},"geometry":{"type":"Point","coordinates":[-40,20]}},{"type":"Feature","properties":{},"geometry":{"type":"Polygon","coordinates":[[[-40.05,19.97],[-39.95,19.97],[-39.95,20.03],[-40.05,20.03],[-40.05,19.97]]]}}]}
```

## 5. Can an image feel the mouse?

5a, hover: <img src="p/hover.svg" height="44" alt="hover probe"> **Works** if it turns pink under the pointer.

5b, a link drawn inside the image: <img src="p/link.svg" height="44" alt="link probe"> **Works** if clicking it goes to your profile.

5c, HTML inside an image: <img src="p/fo.svg" height="90" alt="foreignObject probe"> **Works** if you see a moving pink dot, green bold text, a checkbox and a button. Note whether the checkbox or button react.

5d, image map: <img src="p/map.svg" usemap="#m" height="44" alt="image map probe"><map name="m"><area shape="rect" coords="0,0,110,44" href="#1-can-a-link-open-a-closed-dropdown" alt="left"><area shape="rect" coords="110,0,220,44" href="https://github.com/bgross0" alt="right"></map> **Works** if the two halves go to different places.

5e, hover text: <img src="p/yes.svg" height="30" title="This tooltip is the probe" alt="title probe"> and <abbr title="abbr tooltip">hover this word</abbr>. **Works** if a tooltip appears.

## 6. What can the page sense about you?

Green means the condition is true for your device right now. Note any that surprise you, and which change when you resize, rotate or switch settings.

<picture><source media="(hover: hover)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(hover: hover)"></picture> <code>(hover: hover)</code><br><picture><source media="(any-pointer: coarse)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(any-pointer: coarse)"></picture> <code>(any-pointer: coarse)</code><br><picture><source media="(orientation: landscape)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(orientation: landscape)"></picture> <code>(orientation: landscape)</code><br><picture><source media="(min-height: 800px)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(min-height: 800px)"></picture> <code>(min-height: 800px)</code><br><picture><source media="(min-aspect-ratio: 16/9)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(min-aspect-ratio: 16/9)"></picture> <code>(min-aspect-ratio: 16/9)</code><br><picture><source media="(prefers-contrast: more)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(prefers-contrast: more)"></picture> <code>(prefers-contrast: more)</code><br><picture><source media="(forced-colors: active)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(forced-colors: active)"></picture> <code>(forced-colors: active)</code><br><picture><source media="(color-gamut: p3)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(color-gamut: p3)"></picture> <code>(color-gamut: p3)</code><br><picture><source media="(dynamic-range: high)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(dynamic-range: high)"></picture> <code>(dynamic-range: high)</code><br><picture><source media="(prefers-reduced-motion: reduce)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(prefers-reduced-motion: reduce)"></picture> <code>(prefers-reduced-motion: reduce)</code><br><picture><source media="(min-resolution: 2dppx)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(min-resolution: 2dppx)"></picture> <code>(min-resolution: 2dppx)</code><br><picture><source media="(display-mode: standalone)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(display-mode: standalone)"></picture> <code>(display-mode: standalone)</code><br><picture><source media="(scripting: enabled)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(scripting: enabled)"></picture> <code>(scripting: enabled)</code><br><picture><source media="(update: fast)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(update: fast)"></picture> <code>(update: fast)</code><br><picture><source media="(inverted-colors: inverted)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(inverted-colors: inverted)"></picture> <code>(inverted-colors: inverted)</code><br><picture><source media="(prefers-reduced-transparency: reduce)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(prefers-reduced-transparency: reduce)"></picture> <code>(prefers-reduced-transparency: reduce)</code><br><picture><source media="(min-width: 100px) and (max-width: 99999px)" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="(min-width: 100px) and (max-width: 99999px)"></picture> <code>(min-width: 100px) and (max-width: 99999px)</code><br><picture><source media="print" srcset="p/yes.svg"><img src="p/no.svg" height="30" alt="print"></picture> <code>print</code><br>

## 7. Tags that probably get deleted

**Works** for each one you can see and operate.

7a <input type="checkbox"> checkbox · 7b <button>button</button> · 7c <progress value="60" max="100"></progress> progress · 7d <meter value="0.6"></meter> meter · 7e <input type="range"> slider · 7f <select><option>one</option><option>two</option></select> select

7g <marquee>marquee: am I scrolling?</marquee>

7h <span style="color:#bf3989;font-size:24px">inline style: am I big and pink?</span>

7i <dialog open>dialog: am I a floating box?</dialog>

7j <label for="x7">label</label> · 7k <a href="#6-what-can-the-page-sense-about-you" title="link tooltip" target="_blank">link with target=_blank: do I open a new tab?</a>

7l <video src="p/none.mp4" controls width="200"></video> video tag

7m <details name="g7"><summary>exclusive A</summary>A is open</details><details name="g7"><summary>exclusive B</summary>B is open</details><details name="g7"><summary>exclusive C</summary>C is open</details> **Works** if opening one closes the others.

7n <kbd>kbd</kbd> <samp>samp</samp> <ins>ins</ins> <del>del</del> <mark>mark</mark> <ruby>ruby<rt>rt</rt></ruby> <sup>sup</sup> <sub>sub</sub> <q>q</q> <var>var</var> <dfn>dfn</dfn>

- [ ] 7o task box: can you tick me?

## 8. Colored text without images

```diff
+ 8a: am I green?
- am I red?
! am I orange?
@@ am I purple? @@
```

> [!TIP]
> 8b: am I a colored callout?

8c: `#bf3989` should show a color dot only in issues and comments, not here.
