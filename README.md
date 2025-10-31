# 💡 Event Capture, Propagation, Bubbling and Once

> Small demo to explore DOM event phases (capture vs bubble), stopping propagation, and the `once` listener option.

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-yellow?logo=javascript)
![HTML](https://img.shields.io/badge/HTML5-%3C%2F%3E-orange?logo=html5)
![CSS](https://img.shields.io/badge/CSS3-%23A2B9F3-blue?logo=css3)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 🧠 Overview

This repository contains a tiny browser demo that demonstrates how DOM events travel through the capture and bubble phases, how `Event.prototype.stopPropagation()` affects the flow, and how the `once` option on `addEventListener` causes a handler to be invoked only once.

The markup has three nested `<div>` elements and a `<button>`. Each div has a click listener attached via `addEventListener` and the button also uses the `once` option.

The code is intentionally minimal so you can experiment in DevTools and observe how changing listener options affects the order and number of logs.

---

## 🔧 Technologies Used

- **HTML5** – Minimal page structure in `index.html`
- **CSS** – Simple styling in `style.css` to show nested areas
- **JavaScript (ES6+)** – `querySelectorAll`, arrow functions, listener options (`capture`, `once`)

---

## ✅ Features (what this repo demonstrates)

- ✅ Attach click listeners to nested elements and log which element handled the event
- ✅ Demonstrate bubbling (default) and explain the capture phase
- ✅ Show how `once: true` removes the listener after its first call
- ✅ Show the commented `stopPropagation()` line that you can enable to stop further propagation

---

## 🔎 Code highlights

The examples live in `script.js`. Key snippets:

- Log handler (the handler uses `this` to read the element's class list):

```js
function logText(e) {
	console.log(this.classList.value);
	// e.stopPropagation();  // stop bubbling!
	// console.log(this)
}
```

- Add listeners to the nested `<div>`s with options (here `capture: false` so bubbling is used, and `once: true` so each handler runs once):

```js
const divs = document.querySelectorAll('div');

divs.forEach(div => div.addEventListener('click', logText, {
	capture: false,
	once: true
}));
```

- Button listener using `once: true` (logs and then the listener is removed automatically):

```js
const button = document.querySelector('button');

button.addEventListener('click', () => {
	console.log('click!!!');
}, {
	once: true
});
```

These are intentionally small so you can toggle `capture` to `true` and uncomment `e.stopPropagation()` to see different behaviors.

---

## ✅ Quick correctness notes

- `once: true` causes the browser to remove the listener automatically after the first invocation — useful for one-time actions.
- `capture: true` makes the listener fire during the capture phase (outer elements first, down to target). `capture: false` (the default) fires during the bubble phase (target up to outer elements).
- `stopPropagation()` prevents further handlers in the event's path (capture or bubble depending on when called) from executing.

---

## 🖥️ Getting Started

To run this demo locally:

```powershell
# Open the project folder in your editor
# Open `index.html` in your browser (double-click or right-click → Open with)
# Open DevTools (F12) and watch the Console while you click the nested areas and the button
```

Optional: Use a simple local server (Live Server extension, `npx http-server`, or similar) if you prefer.

---

## 🧠 What to look for (how to test behavior)

1. Click the innermost `.three` area: with default options (`capture: false`) you'll see the target log first then outer elements (bubbling up). Each div handler uses `once: true` in the current code, so each will log only once.
2. Click the button: you should see `click!!!` logged once; subsequent clicks won't log because of `once: true`.
3. Toggle `capture: true` in the listener options and reload the page to observe capture-phase ordering (outer → inner).
4. Uncomment `e.stopPropagation()` in `logText` to stop the event from traveling further; observe which logs disappear.

---

## 🧠 Key Learnings

- How event propagation order changes with capture vs bubble
- How `once` reduces the need to manually remove event listeners
- How `stopPropagation()` influences which handlers run

---

## Next steps (optional enhancements)

- Add a small UI to toggle `capture` and `once` on/off at runtime to visualize phases
- Display visual outlines or labels when an element handles the event (rather than only logging to console)
- Add a short demo showing `event.target` vs `this` inside the handler
- Add tiny automated tests (Puppeteer/Jest) to assert handler counts and order

---

If you want, I can also patch `script.js` to add a toggle UI (capture/once) or demonstrate `stopPropagation()` live — tell me which enhancement you prefer and I'll implement it.
