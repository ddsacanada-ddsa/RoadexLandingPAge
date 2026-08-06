# Roadex landing page

A dependency-free, responsive landing page for Roadex. It explains the app's core loop: capture real cars, identify them with AI, collect cards, and build a personal garage.

## Public website

After the landing-page pull request is merged, GitHub Actions automatically deploys the `main` branch to:

**https://ddsacanada-ddsa.github.io/RoadexLandingPAge/**

## Preview locally

Run any static file server from this directory. For example:

```bash
npx serve .
```

Then open the local URL shown in the terminal.

## Connect the waitlist

Open `script.js` and set `WAITLIST_URL` to the public Google Form URL:

```js
const WAITLIST_URL = "https://forms.gle/example";
```

The button will automatically change from **Waitlist opening soon** to **Join the Roadex waitlist** and open the form in a new tab.
