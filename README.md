# Sol Model Selector

A zero-dependency Web Component that recreates the ChatGPT-style model intelligence picker — pill trigger, settings menu, and an advanced slider with sparkle effects and Ultra-tier celebration.

Inspired by [ChatGPT](https://chatgpt.com). This is an independent UI recreation and is not affiliated with or endorsed by OpenAI.

## Demo

Open `index.html` in a browser, or serve the folder locally:

```bash
python3 -m http.server 8765
```

Then visit `http://localhost:8765`.

## Usage

```html
<sol-model-selector model-name="5.6 Sol" value="1"></sol-model-selector>

<script type="module" src="./sol-model-selector.js"></script>
```

Or open `index.html` for a live demo.

### Attributes

| Attribute     | Type   | Default     | Description                                      |
|---------------|--------|-------------|--------------------------------------------------|
| `model-name`  | string | `5.6 Sol`   | Model label shown in the pill and menu           |
| `value`       | 0–4    | `1`         | Tier index: Light, Medium, High, Extra High, Ultra |

### Properties

- `value` — get/set the tier index (0–4)
- `tier` — read-only tier name (`"Light"`, `"Medium"`, …)

### Events

Listen for `change` on the element:

```js
document.querySelector('sol-model-selector').addEventListener('change', (e) => {
  console.log(e.detail); // { index, tier, model }
});
```

## Features

- Shadow DOM encapsulation — no global CSS leaks
- Accessible slider with keyboard support (arrows, Home, End)
- `prefers-reduced-motion` respected for animations and confetti
- Spring-physics knob snap and canvas sparkle stream on the advanced slider
- Confetti burst when reaching Ultra

## Browser support

Modern browsers with Web Components, Shadow DOM, Canvas 2D, and `ResizeObserver`.

## License

[MIT](./LICENSE)
