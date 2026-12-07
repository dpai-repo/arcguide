# ⚡ ArcGuide — Master the Arc.

**The shop-floor welding field manual that burns metal before you do.**

One self-contained HTML file. Zero dependencies. Zero build step. Open it and strike an arc.

![ArcGuide hero — Master the Arc](screenshots/hero.png)

ArcGuide is a live, interactive field manual for **MIG, TIG, Stick and Flux-Cored** welding. Dial in amperage, voltage and travel speed and watch a real-time arc sandbox show you *exactly* what your parameters do to the bead — porosity blooming when you starve the gas, undercut carving the toes when you outrun the puddle, burn-through punching thin plate. Then read the verdict like a bend test would.

No sign-up. No server. No install. It runs from a double-click, a USB stick, or a shop tablet with no signal — because the whole manual **downloads as one offline file**.

---

## 🔥 Why welders keep it open

- **A live arc, not a static table.** Every slider changes the weld *as it burns*. Heat input carves penetration in real time; the score gauge grades each pass.
- **Four processes, one physics core.** MIG, TIG, Stick and Flux-Cored each get their own controls, arc behaviour, spatter, slag and bead texture — on a shared, honest thermal model.
- **A diagnostic trainer.** Load a flawed weld (porosity, undercut, cold lap, burn-through, slag inclusion, slag entrapment…) and tune it back to a 90+ score. Learn defects by fixing them.
- **Chip the slag.** Stick and flux-cored passes lay a real slag crust. Click **⛏ Chip Slag** and watch it flake off to reveal the bead underneath.
- **Know where your pass sits.** A live heat-input × thickness chart plots your weld against the healthy band, so you can see fusion margin and burn-through risk at a glance.
- **Offline forever.** **⤓ Save Offline Manual** puts the entire guide in a single `.html` file. Add it to a home screen and it's your pocket reference on the floor.

![Four processes — MIG, TIG, Stick, Flux-Cored](screenshots/processes.png)

---

## 🎛️ The Arc Lab

A 160 mm coupon, a torch, and every parameter that matters. TIG burns a tight blue-white cone with stacked-dime ripples and **zero sparks**; Stick throws heavy erratic spatter and lays slag; Flux-Cored smokes and spatters; MIG runs smooth chevrons. Material changes the plate, the heat tint and the physics.

![Arc Lab controls and live coupon](screenshots/arc-lab.png)

**TIG on stainless** — vivid rainbow heat-tint bands, ceramic cup, focused arc:

![TIG stainless rainbow heat tint](screenshots/tig-stainless.png)

**Stick, slag chipped** — the crust flakes away to reveal the bead:

![Stick slag chipped revealing the bead](screenshots/stick-slag-chipped.png)

---

## 📊 See the heat, not just the number

The heat-input × thickness chart maps your current pass onto the healthy band. Zones are hue-coded **and** pattern-filled **and** direct-labelled, so they stay readable for colour-vision-deficient eyes — not just a pretty gradient.

![Heat input versus thickness chart](screenshots/heat-input-chart.png)

---

## 🧭 Also in the box

- **Parameter calculator** — process- and material-aware starting points: amps, volts, travel, wire/rod, gas, polarity, AWS Z49.1 shade minimums, and net heat input. Send any setup straight into the Arc Lab.
- **Joints & positions** — interactive groove diagrams and the six weld positions, with what each one demands.
- **Defect clinic** — eight common defects, decoded: cause, cure, and what it looks like in the pool.
- **Safety & shades** — PPE checklist and shade tables you can actually trust at the hood.

---

## 🚀 Run it

**Locally:** download [`index.html`](index.html) and open it in any modern browser. That's it.

**On the web:** enable GitHub Pages for this repo (Settings → Pages → deploy from `main`, root). The guide serves at your Pages URL.

**On the floor:** open the guide, hit **⤓ Save Offline Manual**, and keep the single file on your phone or tablet. Add to Home Screen for an app-like launch.

No npm, no bundler, no framework, no network required at runtime.

---

## ♿ Built to be used with gloves on

- High-contrast dark shop theme; touch-friendly targets.
- Full keyboard navigation and labelled controls.
- `prefers-reduced-motion` respected: ambient UI cues stay slow and gentle, while the Arc Lab simulation remains real-time and physically accurate.
- Colour-vision-safe charts (pattern + label + luminance, not hue alone).

---

## 🆓 Free. Forever. No license fee.

ArcGuide is released under the **MIT License** — free to use, copy, modify, merge, publish, distribute and sublicense, in personal, educational and commercial work, **at no cost and with no license fee**. See [`LICENSE`](LICENSE).

Use it in your shop, your classroom, your training program, your own product. Attribution appreciated, never required beyond the license notice.

> Starting parameters are exactly that — a starting point. Your WPS, filler datasheet and a test coupon always overrule the internet. Hot metal looks exactly like cold metal. Handle accordingly.

---

## 🗂️ Repo layout

```
index.html        the entire guide (self-contained)
README.md         this file
LICENSE           MIT — free use, no fee
screenshots/      the images above
```

That's the whole product. One file does the work; the rest is documentation.

**Strike an arc. Read the metal. Master the craft.** ⚡
