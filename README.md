# hide-by-date web component

A tiny vanilla JavaScript web component that removes its slotted/light-DOM content when the current time is greater than a provided UTC timestamp.

## Usage

```html
<script type="module" src="./hide-by-date.js"></script>

<hide-by-date timestamp="2026-12-31T23:59:59Z">
	<p>Visible until that UTC timestamp.</p>
</hide-by-date>
```

## Behavior

- Timestamp format: `YYYY-MM-DDTHH:MM:SSZ`
- If `Date.now()` is greater than the timestamp, the component removes its child content.
- If the timestamp is missing or invalid, content remains visible.
- If JavaScript is disabled, content remains visible (progressive enhancement).
