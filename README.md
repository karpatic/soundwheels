# Soundwheels

![Soundwheels webpage snapshot](./image.png)

Live app: https://karpatic.github.io/soundwheels/

Soundwheels is a friendly interactive wheel you can explore in your browser.

It works great as a **feelings wheel**, but it can also represent any 3-level taxonomy (topics → subtopics → items).

- Click a label to hear a sound.
- Great for mood check-ins and English practice.  

## How to use the wheel

- **Move:** click and drag the wheel.
- **Rotate:** use your mouse wheel / trackpad.
- **Listen:** click a label.

## Use your own soundwheel (optional)

You can swap the wheel’s structure in the browser:

- **Download soundwheel (.json):** saves the wheel you’re currently using.
- **Upload soundwheel (.json):** loads a wheel from a JSON file.
- **Reset soundwheel:** goes back to the default `soundwheel.json` shipped with the site.

Your uploaded wheel is saved **only in your browser** (local storage). It does not modify files in this repo.

### Valid soundwheel JSON structure

The wheel is a **3-level nested object** (the labels can be anything — emotions, topics, vocabulary, etc):

- Top-level keys: level-1 category labels (strings)
- Each level-1 key maps to an object whose keys are level-2 labels (strings)
- Each level-2 key maps to an array of level-3 labels (strings)

Minimal example:

```json
{
	"Calm": {
		"Relaxed": ["At ease", "Unhurried"],
		"Grounded": ["Steady", "Present"]
	},
	"Excited": {
		"Eager": ["Motivated", "Ready"]
	}
}
```

Constraints (what the app expects):

- All keys/items must be **non-empty strings**.
- Arrays must contain **at least 1** third-level label.

### Audio filename convention

By default, clicking a label tries to play:

- `./assets/audio/<Label>.wav`

Spaces and punctuation are OK (the filename is URL-encoded). For example, the label `Let down` maps to:

- `./assets/audio/Let%20down.wav`

You can also record your own sounds per-label using the Recorder panel.

## Record your own sounds (optional)

There is a **Recorder** panel for adding your own voice (or any sound).

- Click a label to select it.
- Press **Start**, speak, then press **Stop**.
- Your recording is saved only on *your* device (in your browser).

Top-right menu:

- **Export my audio (.zip)** downloads your saved sounds.
- **Import audio (.zip)** restores them later.
- **Clear my audio** removes your saved sounds. 
